# Claude API 模型核验指南：能验证什么、不能验证什么

很多开发者接入 Claude API、云厂商托管端点或第三方网关时，都会遇到一个问题：请求发过去了，怎么确认对面实际跑的是目标模型，没有发生别名漂移、自动回退，或者被路由到了其他型号？

靠对话问模型「你是 Opus 还是 Sonnet」几乎没有意义。截至 2026 年 11 月，Anthropic 现役四款主力模型（Claude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5）的可靠知识截止日期与训练数据截止日期同为 **2026 年 6 月**，加上系统提示词可以随意改写自我介绍，套话测不出真实模型。

真正具备可观测性的排查手段，分布在**响应体字段、HTTP 响应头、API 参数校验边界、分词器计数与思考块签名**这几层信号中。本文依据 Anthropic 官方 API 与 Claude Code 文档（内容与参数截至 2026 年 11 月），说明各项检查能验证什么、明确不能验证什么，并给出可直接复制执行的 `curl` 与 Python 示例。

---

## 一、排查能力边界总览

| 检查手段 | 能验证什么 | 不能验证什么 |
|---|---|---|
| 对话套话 / 询问型号 | 仅能发现明显答非所问或系统提示词泄露 | 同代模型区分、别名解析结果、代理改写 |
| 响应体 `model` 字段与 `message_start` | 官方别名落点、服务端自动回退后的实际模型 | 中间网关刻意覆盖 JSON 中的 `model` 字符串 |
| HTTP 响应头（`request-id` 等） | 是否直连官方或 AWS 托管、所属组织与工作区 | 响应头不对推理权重做客户端可验的密码学签名 |
| 参数 400 校验边界探测 | 区分不同代际与型号对 `thinking`、`tool_choice`、采样参数的校验规则 | 校验规则完全一致的型号，或同一模型内部仅微调 `effort` |
| 分词器计数（`input_tokens` / `count_tokens`） | 区分 4.7 及之后的新分词器与 4.6 及之前的旧分词器，以及是否被前置注入额外上下文 | 同属新分词器阵营的 5.x 型号之间单靠字数无法区分 |
| 思考块 `signature` 回传校验 | 多轮工具调用中，思考块是否由可验证的 Claude 服务端生成 | 客户端无法离线解密或凭 `signature` 区分 Opus 与 Sonnet |

---

## 二、可验证的五层技术信号

### 1. 响应体 `model` 字段：抓出「别名漂移」与「自动回退」

调用 `POST /v1/messages` 时，非流式响应顶层会返回 `model` 字段；流式模式下，该字段位于首个 `message_start` SSE 事件的 `message.model` 中。本仓库的 [`check_relay.py`](../check_relay.py) 在流式延迟测试中会直接打印这一字段。

即使请求没有经过任何篡改，也有两类官方机制会导致实际服务模型与你预想的不一致。

**第一，Claude Code 与跨平台别名解析差异。**

在 Claude Code 中，`opus`、`sonnet`、`haiku`、`fable` 属于动态别名，在不同后端默认解析目标不同（截至 2026 年 11 月）：

| 后端平台 | `opus` | `sonnet` | `haiku` |
|---|---|---|---|
| Anthropic 官方 API | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
| Claude Platform on AWS | Opus 5.5 | Sonnet 4.6 | Haiku 4.5 |
| Google Cloud (Anthropic managed) | Opus 5.5 | Sonnet 5.5 | Haiku 4.5 |
| Amazon Bedrock | Opus 5.5 | Sonnet 4.5 | Haiku 4.5 |
| Amazon Bedrock（仅 Mantle 端点） | Opus 5.5 | Sonnet 5 | Haiku 4.5 |
| Google Cloud Agent Platform / Microsoft Foundry | Opus 5.5 | Sonnet 5.5 | Haiku 4.5 |

`fable` 别名在 Claude apps gateway 会话中默认解析为 Fable 5，在其他环境默认解析为 Fable 5.2（除非设置了 `ANTHROPIC_DEFAULT_FABLE_MODEL`）。另外需注意，从 4.6 代际起，诸如 `claude-sonnet-4-6`、`claude-opus-5-5` 这类不带日期后缀的 ID 本身就是固定快照，不会自动指向更新版本；只有 4.5 及更早代际的短名称才是滚动别名。

**第二，安全分类器触发的自动回退。**

Claude Fable 系列、Opus 5.5、Sonnet 5.5 与 Opus 5 内置安全分类器。触发策略拦截时：

- 在 Messages API 中，若带上了 Beta 请求头 `anthropic-beta: server-side-fallback-2026-07-01` 并设置 `"fallbacks": "default"`，服务端会自动把请求切到对应分类的备用模型，响应体的 `model` 字段会直接变成备用模型 ID。
- 在 Claude Code（v2.1.219 及以上）中，Fable 系列与 Opus 5.5 遇到生物类拦截会回退到 Opus 5，遇到网络安全类拦截会回退到 Opus 4.8；Sonnet 5.5 与 Opus 5 遇到网络安全类拦截会分别回退到 Sonnet 5 与 Opus 4.8（无生物类回退）。回退发生后，当前会话会继续停留在备用模型上，直到手动执行 `/model` 切回。

在 Claude Code 内，随时可以执行 `/status` 核对当前模型与配置文件来源，或在自定义状态栏（`/statusline`）中读取传入 JSON 的 `model.id` 与 `model.display_name`。文档也明确提醒：`ANTHROPIC_BASE_URL` 只改变请求发往的地址，不改变对方实际路由的模型。

---

### 2. HTTP 响应头与请求 ID：核对流量落点

直连 Anthropic 官方 API（`api.anthropic.com`）时，响应头会附带以下可用于核对归属与限流的字段：

| 响应头 | 含义 |
|---|---|
| `request-id` | 全局唯一请求 ID（例如 `req_018EeWyXxfu5pfWkrYcMdjWG`），报错 JSON 中的 `request_id` 与之一致 |
| `anthropic-organization-id` | 凭据所属的组织 ID |
| `anthropic-workspace-id` | 凭据解析到的工作区 ID（`wrkspc_` 前缀，包含默认工作区；鉴权前失败或无工作区作用域的请求不返回） |
| `anthropic-ratelimit-requests-*` / `anthropic-ratelimit-tokens-*` | 限流配额、剩余额度与重置时间（RFC 3339） |

若通过 Claude Platform on AWS 调用，响应头还会额外包含 AWS 的 `x-amzn-requestid`。使用 `curl -sS -i` 查看响应头，或检查官方 `/v1/models` 端点：

```bash
# 查看响应头与返回模型字段
curl -sS -i https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "max_tokens": 32,
    "messages": [{"role": "user", "content": "Reply with OK."}]
  }'
```

```bash
# 列出当前凭据可用模型及其能力声明
curl -sS https://api.anthropic.com/v1/models \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"
```

在 Python SDK 中，可通过响应对象的 `_request_id` 读取请求 ID，或使用 `client.messages.with_raw_response.create(...)` 获取完整 HTTP 响应头；TypeScript SDK 对应为 `.withResponse()`。把 `request-id`、`anthropic-workspace-id` 与官方控制台用量对照，就能确认请求是否落进了对应账户。

---

### 3. API 参数 400 边界探测：利用官方校验矩阵

即使某个转发层刻意覆盖了响应体里的 `model` 字段，不同代际和档位的 Claude 模型对参数的 HTTP 400 拒绝规则也存在硬性差异。截至 2026 年 11 月，官方 `thinking` 与强制 `tool_choice` 校验矩阵如下：

| 模型 | 不传 `thinking` | `thinking: disabled` | `thinking: between_tools` | `thinking: enabled` + `budget_tokens` | 强制工具调用（`tool_choice: any` / `tool`） |
|---|---|---|---|---|---|
| Fable 5.2 / Opus 5.5 | 自适应思考 | **400 报错** | **400 报错** | **400 报错** | **400 报错** |
| Sonnet 5.5 | 自适应思考 | **400 报错** | `low`/`medium`/`high` 可用，`xhigh`/`max` 报 400 | **400 报错** | **400 报错** |
| Haiku 5.5 | 自适应思考 | `high` 及以下可用，`xhigh`/`max` 报 400 | **400 报错** | **400 报错** | 正常执行 |
| Opus 5 | 自适应思考 | `high` 及以下可用，`xhigh`/`max` 报 400 | **400 报错** | **400 报错** | 正常执行（自适应模式下） |
| Sonnet 5 | 自适应思考 | 正常关闭 | **400 报错** | **400 报错** | 正常执行（自适应模式下） |
| Opus 4.8 / Opus 4.7 | 关闭思考 | 正常关闭 | **400 报错** | **400 报错** | 正常执行 |
| Opus 4.6 / Sonnet 4.6 | 关闭思考 | 正常关闭 | **400 报错** | 可用（已弃用） | 仅关闭思考时可用 |
| Opus 4.5 / Sonnet 4.5 / Haiku 4.5 | 关闭思考 | 正常关闭 | **400 报错** | 可用 | 仅关闭思考时可用 |

这张表里有几组可直接用于交叉验证的信号：

1. **区分 4.5 与 4.7+ / 5.x**：如果声称是 Sonnet 5.5 或 Opus 5.5 的接口接受了 `thinking: {"type": "enabled", "budget_tokens": 1024}`，或者对 `thinking: {"type": "adaptive"}` 报 400，底层模型属于 4.5 或更老版本（甚至非 Claude 兼容层）。
2. **区分 Opus 5.5、Sonnet 5.5 与 Haiku 5.5**：
   - Opus 5.5（以及 Fable 5.2）对 `disabled` 和 `between_tools` 一律返回 400；
   - Sonnet 5.5 拒绝 `disabled`，但接受 `between_tools`（默认 `high` 及以下 effort）；
   - Haiku 5.5 正好相反，接受 `disabled`（`high` 及以下 effort），拒绝 `between_tools`，且允许强制 `tool_choice`。
3. **采样参数与 API 版本校验**：从 `anthropic-version: 2026-10-21` 起，任意模型请求中携带 `temperature`、`top_p`、`top_k` 均返回 400。在更早的 API 版本下，4.7 及之后模型（含 5.x 全系）对非默认的 `temperature`、`top_p`（默认 `0.99`，传 `1` 会报错）、`top_k` 同样返回 400，且同时传入 `temperature` 与 `top_p` 也会报 400。

下面是一个零外部依赖的 Python 3 探测脚本，通过发送 3 个极小 `max_tokens` 请求（会产生少量真实调用费用），核对指定端点对 `disabled`、`between_tools` 与 `enabled` 的 HTTP 状态码是否符合目标模型预期：

```python
import json
import os
import sys
import urllib.error
import urllib.request

BASE_URL = os.environ.get("ANTHROPIC_BASE_URL", "https://api.anthropic.com").rstrip("/")
API_KEY = os.environ["ANTHROPIC_API_KEY"]
MODEL = sys.argv[1] if len(sys.argv) > 1 else "claude-sonnet-5-5"

CASES = [
    ("disabled", {"type": "disabled"}),
    ("between_tools", {"type": "between_tools"}),
    ("enabled_1024", {"type": "enabled", "budget_tokens": 1024}),
]

for name, thinking_cfg in CASES:
    body = json.dumps({
        "model": MODEL,
        "max_tokens": 16,
        "thinking": thinking_cfg,
        "messages": [{"role": "user", "content": "OK"}],
    }).encode()
    req = urllib.request.Request(
        f"{BASE_URL}/v1/messages",
        data=body,
        method="POST",
        headers={
            "content-type": "application/json",
            "anthropic-version": "2023-06-01",
            "x-api-key": API_KEY,
            "authorization": f"Bearer {API_KEY}",
        },
    )
    try:
        with urllib.request.urlopen(req, timeout=30) as resp:
            data = json.loads(resp.read().decode())
            print(f"{name:14s} -> HTTP {resp.status}, resp.model={data.get('model')}")
    except urllib.error.HTTPError as e:
        err = e.read().decode("utf-8", "ignore")[:180]
        print(f"{name:14s} -> HTTP {e.code}, body={err}")
```

以 `claude-sonnet-5-5` 为例，直连官方时的预期输出为 `disabled` 返回 400、`between_tools` 返回 200、`enabled_1024` 返回 400。若测 `claude-opus-5-5`，三者应全部返回 400。

---

### 4. 分词器与 `input_tokens` 校准

根据 Anthropic 官方定价文档说明，Claude 4.7 及之后的模型（含 Mythos Preview 及 5.x 系列）启用了新一代分词器，同一段文本算出的 token 数量比 Claude Sonnet 4.6 及更早模型**多出约 30%**（具体增幅取决于文本内容与语言分布）。

因此，固定发送同一段无工具、无系统提示词的英文校准文本，观察返回的 `usage.input_tokens`（或调用免费的 `POST /v1/messages/count_tokens`），可以发现两类异常：

- **差出几十到上千 token**：上游网关可能在请求前注入了隐藏的 `system` 提示词或工具定义。
- **整体少约 20%–30% 或数值完全不同步**：底层实际运行的可能是 4.6 及更早代际的旧分词器模型，或者并非 Claude 分词体系。

本仓库 [`check_relay.py`](../check_relay.py) 的第 2 项「计数」测试固定使用同一段英文校准文本 `COUNT_TEXT`，可直接用于横向对比不同渠道对同一模型的 `input_tokens` 输出。

---

### 5. 思考块 `signature` 与多轮回传校验

在开启思考模式时，每个 `thinking` 内容块都会携带一个加密的 `signature` 字段（流式模式下在 `content_block_stop` 之前通过 `signature_delta` 事件下发）。当包含工具调用的多轮对话把上一步完整的 `thinking` 块原样回传给 API 时，服务端会校验该 `signature` 是否真实由 Claude 生成。

此外，截至 2026 年 11 月，在具有「保留思考（preserved thinking）」和「账号绑定」特性的模型上（包括 Claude Fable 5.2、Mythos 5.2、Sonnet 5.5、Haiku 5.5），思考块仅在生成它的同一账号（或已关联账号）中有效，且服务端会做前缀一致性检查（修改 `system`、`tools` 或历史消息会触发 400 错误或丢弃块）。如果中间代理伪造了 `thinking` 块或修改了 `signature`，在标准多轮工具调用回传测试中就会直接报错。

---

## 三、明确不能验证的 3 件事

做排查时同样需要清楚技术边界，避免把不可测指标当成证据：

1. **客户端离线验签**：`signature` 是不透明加密字符串，官方明确要求客户端不要尝试解析或解码。外部调用方既无法本地解密它，也无法仅靠一个 `signature` 字符串离线判断它来自 Opus 5.5 还是 Fable 5.2。
2. **主观体感或单轮答题测同代模型**：Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 知识截止均为 2026 年 6 月，且推理采样存在随机性。某次回答简短或失误，可能是 `effort` 档位偏低或提示词表述模糊所致，不能单靠一两次对话断言模型被替换。
3. **肉眼分辨 `effort` 档位调整**：在简单问题上，`low` 与 `high` 的最终文本差异很小。要确认 `output_config.effort` 是否真正生效，应检查响应 `usage` 中的 `output_tokens` 与只读观测字段 `output_tokens_details.thinking_tokens`（记录内部推理消耗的 token 数，始终小于或等于 `output_tokens`）。

---

## 四、实用核查建议

1. **生产代码固定完整模型 ID**：在 API 调用与配置文件中优先写明确的模型 ID（例如 `claude-opus-5-5`、`claude-sonnet-5-5`），减少跨平台别名差异，并将响应体 `model` 与响应头 `request-id` 记入日志。
2. **排查新渠道或自建网关**：先运行 `python3 check_relay.py --base-url <地址> --model <模型ID>` 核对 `model` 回显、`input_tokens` 校准与缓存命中，再用本文第二节的 `thinking` 400 边界脚本验证目标型号的协议一致性。
3. **Claude Code 会话怀疑模型漂移**：先敲 `/status` 查看当前生效模型与配置来源，并检查对话历史中是否出现过安全分类器回退提示；如需切回，执行 `/model <目标模型>`。

---

## 参考资料

以下内容核对于 2026 年 11 月：

- [Models overview](https://platform.claude.com/docs/en/models/overview)
- [Model IDs and versioning](https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions)
- [Messages API reference](https://platform.claude.com/docs/en/api/messages)
- [API overview (Response headers)](https://platform.claude.com/docs/en/api/overview)
- [Thinking & Thinking encryption](https://platform.claude.com/docs/en/build-with-claude/thinking)
- [Preserved thinking](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)
- [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
- [Pricing (Tokenizer note)](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude Code Model configuration](https://code.claude.com/docs/en/model-config)
