# Claude API 批处理（Message Batches API）实战指南

离线评估、批量分类、内容审核、大批量文档抽取或长文本生成这类不需要实时等待响应的任务，可以直接走 Anthropic 的 Message Batches API（`/v1/messages/batches`）。它支持异步批量提交 Messages 请求，输入和输出统一按标准价的 **50%** 计费，且拥有独立于同步 `/v1/messages` 的速率限制，可与 Prompt Caching 折扣叠加。

本文依据 Anthropic 官方文档整理，所有价格、限额、参数名、模型支持列表与接口契约均核对于 **截至 2026 年 12 月** 的最新官方说明。

---

## 一、核心边界与硬上限（截至 2026 年 12 月）

决定是否采用 Message Batches API 前，先确认它的硬约束与平台边界：

| 维度 | 官方规则 |
|---|---|
| 单批规模上限 | 最多 **100,000** 条 Message 请求，或总请求体 **256 MB**（先到者为准，超限返回 HTTP `413 request_too_large`） |
| 处理耗时与过期 | 系统尽快异步处理，多数批次在 **1 小时内** 完成；最长处理窗口为 **24 小时**，超时未完成的请求标记为 `expired` |
| 结果保留时长 | 自批次 `created_at`（创建时间，按创建计而非结束时间）起保留 **29 天**，过期后无法再下载结果 |
| 作用域隔离 | 按 Claude Console 的 Workspace 隔离，仅同一 Workspace 的 API 凭证或有权限的控制台成员可访问 |
| `max_tokens` 下限 | 批内每条请求的 `max_tokens` 必须 `>= 1`（不支持 `max_tokens: 0` 的缓存预热） |
| 预算上限注意 | 因高并发异步处理，批次实际消费可能轻微超出 Workspace 配置的 Spend Limit |
| 支持的云平台 | Claude API（一方）、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed）；**Managed Agents 不支持** |
| ZDR / HIPAA 合规 | **均不适用**（异步处理要求服务端存储输入与输出最长 29 天） |

### 支持与不支持的参数

几乎所有标准 Messages API 能力都可以在批处理中使用，包括：Vision（图片/文档）、客户端与服务端工具（web search、web fetch、code execution、MCP connectors、advisor、tool search）、`system` 提示词、多轮对话、Extended thinking 以及多数 beta 特性。单批内可以混装不同模型和不同类型的请求，彼此独立执行。

以下参数在批处理中**不支持**，传入会触发校验报错：

| 不支持的参数 / 特性 | 原因 |
|---|---|
| `stream: true` | 批处理结果以单个 `.jsonl` 文件流式返回，不提供逐条 SSE 流 |
| `speed`（Fast mode） | Fast mode 用于优化同步延迟，不适用于异步批处理 |
| `fallbacks`（服务端回退） | 批处理不支持自动回退，拒绝或失败需按结果重新提交 |
| `max_tokens: 0` | 异步批处理里的临时缓存可能在后续请求到达前过期，禁止预热 |
| `tool_result` 的 `status` 字段与 `wait_20261101` 工具 | Async tools 不可用于批处理 |

---

## 二、官方批处理定价与 Prompt Caching 叠加（截至 2026 年 12 月）

Message Batches API 对所有 token 消耗（含输入、输出与特殊 token）按标准价的 **50%** 计费。以下为现役主力模型官方批处理单价（美元 / 百万 token）：

| 模型 | 模型 ID 示例 | 批处理输入（50%） | 批处理输出（50%） |
|---|---|---|---|
| Claude Fable 5.2 | `claude-fable-5-2` | $4 / MTok | $20 / MTok |
| Claude Opus 5.5 | `claude-opus-5-5` | $2 / MTok | $10 / MTok |
| Claude Opus 5 / 4.8 / 4.7 / 4.6 | `claude-opus-5` 等 | $2.50 / MTok | $12.50 / MTok |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | $1 / MTok | $5 / MTok |
| Claude Sonnet 5 | `claude-sonnet-5` | $1 / MTok | $5 / MTok |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | $1.50 / MTok | $7.50 / MTok |
| Claude Haiku 5.5（单条提示 <= 100,000 token） | `claude-haiku-5-5` | $0.05 / MTok | $0.25 / MTok |
| Claude Haiku 5.5（单条提示 > 100,000 token） | `claude-haiku-5-5` | $0.25 / MTok | $1.25 / MTok |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | $0.50 / MTok | $2.50 / MTok |

长上下文计费规则同样适用：

- Claude 4.6 及后续模型（Haiku 5.5 除外）在整个 1M token 上下文窗口内均按统一标准价执行 50% 批处理折扣，无长上下文加价。
- Claude Haiku 5.5 按**单条请求的总输入长度**（含普通输入 + 缓存写 + 缓存读）独立判定档位：超过 100,000 token 的单条请求按高档计费，同批中未超线的请求仍按低档计费。

### 与 Prompt Caching 叠加折扣怎么算

官方明确支持 **Batch 50% 折扣与 Prompt Caching 倍率相乘叠加**（如果启用了 `inference_geo: "us"` 数据驻留的 `1.1x` 倍率，同样叠乘）。

各分项的叠加倍率公式：

- **批处理 + 5 分钟缓存写** = 标准输入价 × `0.5` × `1.25`（即标准输入的 `0.625x`）
- **批处理 + 1 小时缓存写** = 标准输入价 × `0.5` × `2`（即标准输入的 `1.0x`）
- **批处理 + 缓存读**：
  - Claude Fable 5.2 / Mythos 5.2（缓存读 `0.025x`）：`$8 × 0.5 × 0.025 = $0.10 / MTok`
  - Claude Opus 5.5（缓存读 `0.05x`）：`$4 × 0.5 × 0.05 = $0.10 / MTok`
  - Claude Sonnet 5.5（缓存读 `0.05x`）：`$2 × 0.5 × 0.05 = $0.05 / MTok`
  - 其他模型（缓存读 `0.1x`）：标准输入价 × `0.05`（如 Sonnet 4.6 为 `$0.15 / MTok`）

在批处理里提高缓存命中率的 3 个实操建议：

1. **所有共享前缀的请求都必须带上完全一致的 `cache_control` 块**，且放在靠前的 `tools` / `system` 段中，把每条样本不同的内容放到末尾的 `messages` 里。
2. **优先使用 1 小时 TTL（`"ttl": "1h"`）**：批处理常常超过 5 分钟才跑完，默认的 5 分钟缓存容易中途过期导致反复重写入；1 小时缓存写只需额外 2 次命中即可回本。
3. **理性预期命中率**：由于批处理由后台异步并发调度，缓存命中属于尽力而为（best-effort），官方给出的典型命中率区间在 **30% 到 98%** 之间，取决于批次规模与流量连续性。

---

## 三、独立速率限制与免 Ramp Limit 优势（截至 2026 年 12 月）

Message Batches API 拥有独立限流，**不消耗** `/v1/messages` 同步接口的 RPM / ITPM / OTPM 配额，也**不受**同步接口的 Ramp Limit（阶梯爬坡限流）约束。在突发大批量离线任务时，直接走 Batch 比在同步接口上自己做限速退避更稳。

官方限流按账号用量等级（Usage tier）在所有模型间共享：

| 用量等级（Usage tier） | Batches API 接口 RPM 上限 | 队列中允许同时等待处理的请求总数 | 单批最大请求数 |
|---|---|---|---|
| Start | 1,000 | 200,000 | 100,000 |
| Build | 2,000 | 300,000 | 100,000 |
| Scale | 4,000 | 500,000 | 100,000 |
| Custom | 联系商务 / 控制台申请更高配额 | 自定义 | 100,000 |

注意区分两个概念：

- **RPM 上限**：针对 `/v1/messages/batches*` 的 HTTP API 调用次数（创建、查询、列表、取消、删除、拉结果）。
- **队列在途上限**：同一时间所有处于 `in_progress` 状态批次里尚未处理完成的子请求总数。单批最多 100,000 条，Start 等级下最多可以并行挂起 2 个满载批次。

---

## 四、完整生命周期与可复制命令

Message Batches API 共包含 6 个核心端点（统一使用请求头 `anthropic-version: 2026-10-21`）：

| 操作 | 方法与路径 | 说明 |
|---|---|---|
| 创建批次 | `POST /v1/messages/batches` | 提交 `requests` 数组，立即返回 `in_progress` 状态的批次对象 |
| 查询状态 | `GET /v1/messages/batches/{message_batch_id}` | 查看 `processing_status` 与 `request_counts` |
| 列出批次 | `GET /v1/messages/batches` | 分页查看当前 Workspace 内的历史批次 |
| 流式取结果 | `GET /v1/messages/batches/{message_batch_id}/results` | `processing_status == "ended"` 后按 `.jsonl` 逐行流式下载 |
| 取消批次 | `POST /v1/messages/batches/{message_batch_id}/cancel` | 状态变为 `canceling`，终止后进入 `ended` 并保留已跑完的部分结果 |
| 删除批次 | `DELETE /v1/messages/batches/{message_batch_id}` | 仅限已结束（`ended`）的批次；运行中批次需先取消再删除 |

### 1. 创建批次（带 1 小时 Prompt Caching 示例）

每条子请求由 `custom_id` 和 `params` 组成：

- `custom_id` 必须匹配正则 `^[a-zA-Z0-9_-]{1,64}$`，且在同一批次内**唯一**。
- 提交前，建议先拿其中 1 条 `params` 直接调用一次同步 `/v1/messages` 验证格式，因为批处理对每条 `params` 的详细校验是异步执行的。

```bash
export ANTHROPIC_BASE_URL="${ANTHROPIC_BASE_URL:-https://api.anthropic.com}"
export ANTHROPIC_API_KEY="你的_API_KEY"

curl -sS "$ANTHROPIC_BASE_URL/v1/messages/batches" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "requests": [
      {
        "custom_id": "doc-001",
        "params": {
          "model": "claude-sonnet-5-5",
          "max_tokens": 1024,
          "system": [
            {
              "type": "text",
              "text": "你是代码安全审计员。下面附上超过 512 token 的完整审计规范和检查清单...(此处替换为共享长规则正文)...",
              "cache_control": { "type": "ephemeral", "ttl": "1h" }
            }
          ],
          "messages": [
            { "role": "user", "content": "请审计第一段代码并按 JSON 输出高危项。" }
          ]
        }
      },
      {
        "custom_id": "doc-002",
        "params": {
          "model": "claude-sonnet-5-5",
          "max_tokens": 1024,
          "system": [
            {
              "type": "text",
              "text": "你是代码安全审计员。下面附上超过 512 token 的完整审计规范和检查清单...(此处替换为共享长规则正文)...",
              "cache_control": { "type": "ephemeral", "ttl": "1h" }
            }
          ],
          "messages": [
            { "role": "user", "content": "请审计第二段代码并按 JSON 输出高危项。" }
          ]
        }
      }
    ]
  }'
```

创建后会立即返回如下结构（记下其中的 `id`）：

```json
{
  "id": "msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d",
  "type": "message_batch",
  "processing_status": "in_progress",
  "request_counts": {
    "processing": 2,
    "succeeded": 0,
    "errored": 0,
    "canceled": 0,
    "expired": 0
  },
  "ended_at": null,
  "created_at": "2026-12-19T02:00:00.000000Z",
  "expires_at": "2026-12-20T02:00:00.000000Z",
  "cancel_initiated_at": null,
  "results_url": null
}
```

### 2. 轮询状态、流式拉取结果、取消与删除（`curl`）

```bash
export BATCH_ID="msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d"

# 1. 查询状态（循环直到 processing_status 为 "ended"）
curl -sS "$ANTHROPIC_BASE_URL/v1/messages/batches/$BATCH_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"

# 2. 流式保存 .jsonl 结果到本地（不要一次性读入内存）
curl -sS "$ANTHROPIC_BASE_URL/v1/messages/batches/$BATCH_ID/results" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -o "batch_${BATCH_ID}.jsonl"

# 3. 取消尚未结束的批次（不会立即生效，需继续轮询至 ended）
curl -sS -X POST "$ANTHROPIC_BASE_URL/v1/messages/batches/$BATCH_ID/cancel" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"

# 4. 删除已结束的批次（释放敏感数据，不再等待 29 天自动过期）
curl -sS -X DELETE "$ANTHROPIC_BASE_URL/v1/messages/batches/$BATCH_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"
```

### 3. Python SDK 端到端模板（轮询 + 流式解析 + 按错误分类重试）

```python
import time
import anthropic

# 如果接入自定义兼容网关，可通过 base_url 参数或 ANTHROPIC_BASE_URL 环境变量指定
client = anthropic.Anthropic()

batch_id = "msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d"

# 1. 每 60 秒轮询一次，直到 processing_status 变为 ended
while True:
    batch = client.messages.batches.retrieve(batch_id)
    print(batch.processing_status, batch.request_counts)
    if batch.processing_status == "ended":
        break
    time.sleep(60)

# 2. 流式逐行读取结果，按 custom_id 关联，并对失败项做分流
retry_ids = []
fix_ids = []

for entry in client.messages.batches.results(batch_id):
    cid = entry.custom_id
    outcome = entry.result

    if outcome.type == "succeeded":
        usage = outcome.message.usage
        text = "".join(
            block.text for block in outcome.message.content if block.type == "text"
        )
        print(
            f"[OK] {cid} in={usage.input_tokens} "
            f"cache_read={getattr(usage, 'cache_read_input_tokens', 0)} "
            f"out={usage.output_tokens} chars={len(text)}"
        )
    elif outcome.type == "errored":
        err_type = outcome.error.error.type
        if err_type == "invalid_request_error":
            # 参数校验错误：必须修复请求体后再重提
            fix_ids.append((cid, outcome.error.error.message))
        else:
            # 服务端临时错误：可直接原样重提下一批
            retry_ids.append(cid)
    elif outcome.type in ("expired", "canceled"):
        # 未送到模型执行，不计费，可直接加入补跑批次
        retry_ids.append(cid)

print("需修复参数后重提:", fix_ids)
print("可直接补跑:", retry_ids)
```

---

## 五、进阶能力：服务端工具与 300K 扩展输出（Beta）

### 1. 服务端工具与 `pause_turn` 续跑

批处理完整支持服务端工具（web search、web fetch、code execution、MCP connectors、advisor、tool search），并复用与同步接口相同的服务端循环。

有两个批处理特有行为需要注意：

- **单轮可执行更多工具循环**：由于异步 worker 无需维持长连接，批处理在返回 `stop_reason: "pause_turn"` 前可以跑完更多次内部迭代。如果结果里仍出现 `stop_reason: "pause_turn"`，说明任务未收尾，把该条助手返回内容拼进对话历史，发下一条批处理或同步请求续跑即可。
- **`web_search` 组织级自动节流**：为了防止高并发批处理打穿整个组织的 `web_search` 速率限制，批处理 worker 会自动限速并重试；你不需要写重试代码，但大批量搜索任务总耗时可能会拉长。

### 2. 300K 扩展输出（仅限 Batches API，Beta）

生成整本书草稿、超长技术手册、全量数据抽取或超长推理链时，可以加请求头 `anthropic-beta: output-300k-2026-03-24`，将单条批处理请求的 `max_tokens` 上限从默认的 **128,000** 提高到 **300,000**。

该 beta 特性**仅在 Message Batches API 可用**，按标准批处理价格计费，模型支持范围如下（截至 2026 年 12 月）：

| 模型系列 | 默认 `max_tokens` 上限 | 启用 `output-300k-2026-03-24` 后上限 |
|---|---|---|
| Claude Opus 5.5 / 5 / 4.8 / 4.7 / 4.6 | 128K | **300K** |
| Claude Sonnet 5.5 / 5 / 4.6 | 128K | **300K** |
| Claude Haiku 5.5 | 128K | **300K** |
| Claude Fable 5.2 / 5.1 / 5、Mythos 5.2 / 5.1 / 5 / Preview | 128K | 不支持 |
| Claude Opus 4.5、Haiku 4.5 | 64K | 不支持 |

`curl` 调用示例：

```bash
curl -sS "$ANTHROPIC_BASE_URL/v1/messages/batches" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: output-300k-2026-03-24" \
  -H "content-type: application/json" \
  -d '{
    "requests": [
      {
        "custom_id": "long-spec-001",
        "params": {
          "model": "claude-opus-5-5",
          "max_tokens": 300000,
          "messages": [
            { "role": "user", "content": "撰写一份完整的分布式共识系统设计与运维手册。" }
          ]
        }
      }
    ]
  }'
```

官方提示：单条 300,000 token 的输出可能需要**超过 1 小时**才能生成完毕，拆批时要为 24 小时过期窗口留足余量。

---

## 六、结果状态、计费边界与 6 个常见坑排查

批次进入 `ended` 后，`.jsonl` 里的每一行都对应以下 4 种结果之一：

| `result.type` | 含义 | 是否计费 |
|---|---|---|
| `succeeded` | 生成成功，包含完整 `message` 与 `usage` | **按批处理 50% 价格计费** |
| `errored` | 参数校验失败或服务端错误，未生成消息 | **不计费** |
| `canceled` | 请求送入模型前被用户取消 | **不计费** |
| `expired` | 超过 24 小时仍未送入模型执行 | **不计费** |

单条请求失败不会影响同批内其他请求的正常执行。

### 6 个高频坑排查表

| 现象 / 报错 | 根因 | 处理办法 |
|---|---|---|
| 提交即报 HTTP `413 request_too_large` | 请求体超过 256 MB，或条数超过 100,000 | 按文件体积（如每批 <= 100 MB）或条数切分为多个批次提交 |
| 创建返回 200，等完却大面积 `errored`（`invalid_request_error`） | `params` 校验在异步阶段完成，提交接口只做外层结构检查 | 提交前先抽 1 条 `params` 走同步 `/v1/messages` 干跑验证；检查是否混入了 `stream: true`、`speed`、`max_tokens: 0` 等禁用参数 |
| 解析结果后发现样本和回答对不上 | `.jsonl` 返回顺序**不保证**与提交时的数组顺序一致 | 严禁按行号对齐；始终通过每行的 `custom_id` 字段建立映射 |
| 一个月后再拉 `results_url` 失败 | 结果保留期 29 天自 **`created_at`** 起算，到点后无法下载 | 轮询到 `ended` 后立即拉取落盘到自有存储；涉及敏感数据时拉完即调用 `DELETE` 清理 |
| 调用 `DELETE /v1/messages/batches/{id}` 报错 | 批次仍处于 `in_progress` 或 `canceling` 状态 | 先调用 `POST .../cancel`，轮询确认 `processing_status == "ended"` 后再执行 `DELETE` |
| 接入第三方兼容网关时批处理报 404 / 501 或扣费偏高 | 部分网关只代理了 `/v1/messages`，未透传 `/v1/messages/batches*`，或未对批处理按 50% 折扣计费 | 先用 2 条极短文本打一笔测试批，验证：① `POST`、`GET`、`/results`、`/cancel` 四个路径是否畅通；② 账单明细是否按同步价 50% 扣费 |

### 自定义网关 Batches 能力快速探活命令

在把大批量任务发往自定义 Base URL 之前，可以先用下面这条最小请求确认网关是否支持批处理路由（若返回 `404` / `405` / `501` 说明该网关未开放此端点）：

```bash
curl -i -sS "$ANTHROPIC_BASE_URL/v1/messages/batches?limit=1" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"
```

正常支持 Batches API 的渠道会返回 HTTP `200` 及 JSON 格式的 `{"data": [...], "has_more": ..., "first_id": ..., "last_id": ...}`。

---

## 参考资料

- [Batch processing - Anthropic Docs](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- [Pricing - Anthropic Docs](https://platform.claude.com/docs/en/about-claude/pricing)
- [Rate limits (Message Batches API) - Anthropic Docs](https://platform.claude.com/docs/en/api/rate-limits#message-batches-api)
- [Prompt caching - Anthropic Docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Thinking & Output limits - Anthropic Docs](https://platform.claude.com/docs/en/build-with-claude/thinking#output-limits)
- [Delete a Message Batch API Reference](https://platform.claude.com/docs/en/api/messages/batches/delete)
