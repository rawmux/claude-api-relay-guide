# Claude Code 网关协议兼容与企业网络配置指南

基础的 `ANTHROPIC_BASE_URL` 与凭据配置只能跑通首条消息（基础接入见 [Claude Code 接入自定义网关 / Base URL](claude-code-gateway.md)）。实际把 Claude Code 接入自建 LLM 网关、API 代理或企业内网防火墙后，高频故障往往出在协议细节上：网关剥离了 `anthropic-beta` 导致 400、合并了 `system` 块导致缓存归零、吞掉 SSE `ping` 触发流式断连、改写上游错误体打断客户端自动降级重试，或者企业 TLS 代理与 mTLS 证书未生效。

本文依据 Claude Code 官方文档编写（端点、请求头、超时阈值与版本行为截至 **2026 年 12 月**），面向两类读者：

1. **网关与代理维护者**：核对必须原样透传的端点、请求头、响应头、流式事件与错误体契约；
2. **使用自定义网关或企业代理的开发者**：配置 `HTTPS_PROXY`、自定义 CA、mTLS、流式看门狗与降级开关，定位协议不兼容问题。

---

## 一、API 格式、端点与非网关直连流量

Claude Code 通过环境变量决定向网关发送哪一种 API 协议格式。网关至少需要暴露其中一种格式对应的端点：

| API 格式 | 客户端启用变量 | 必选与可选端点 | 必须原样透传的核心字段 |
|---|---|---|---|
| Anthropic Messages | `ANTHROPIC_BASE_URL` | `/v1/messages`、`/v1/messages/count_tokens`（可选） | 请求头 `anthropic-beta`、`anthropic-version`；使用 claude.ai 登录透传上游时还需保留 `Authorization` |
| Amazon Bedrock InvokeModel | `ANTHROPIC_BEDROCK_BASE_URL` + `CLAUDE_CODE_USE_BEDROCK=1` | `/model/{model}/invoke`、`/model/{model}/invoke-with-response-stream`、`/model/{model}/count-tokens`（可选） | 请求体 `anthropic_beta`、`anthropic_version` |
| Google Cloud Agent Platform（原 Vertex AI） | `ANTHROPIC_VERTEX_BASE_URL` + `CLAUDE_CODE_USE_VERTEX=1` | `:rawPredict`、`:streamRawPredict`、`count-tokens:rawPredict`（可选） | 请求头 `anthropic-beta`、`anthropic-version` 及请求体 `anthropic_version` |

补充说明：

- **Microsoft Foundry 与 Claude Platform on AWS**：两者均采用 Anthropic Messages 格式，分别通过 `ANTHROPIC_FOUNDRY_BASE_URL` 和 `ANTHROPIC_AWS_BASE_URL` 配置。前置代理 Claude Platform on AWS 时，还必须原样透传 `anthropic-workspace-id` 请求头。
- **按路径前缀匹配，不要匹配完整 URL**：Anthropic Messages 推理请求实际发往 `/v1/messages?beta=true`；Google Cloud Agent Platform 的方法后缀拼在模型路径之后（如 `/projects/{project}/locations/{location}/publishers/anthropic/models/{model}:streamRawPredict`）。
- **`count_tokens` 是唯一可选端点**：网关未实现该端点不会中断对话，但 Claude Code 会退回按字符数估算，`/context` 面板中的上下文占用变为近似值。
- **启动探测流量可安全拒绝**：Anthropic Messages 网关会收到 `HEAD /api/hello` 连接预热请求（配置了 HTTP 代理或客户端证书时会跳过）；Bedrock 网关会收到 `GET /inference-profiles?type=SYSTEM_DEFINED` 与 `GET /inference-profiles/{profile}`。
- **两类绕过 `ANTHROPIC_BASE_URL` 的直连检查**：
  - **Fast Mode 可用性检查**直接请求 `api.anthropic.com`（会走 HTTP 代理，但不走 `ANTHROPIC_BASE_URL`）。内网阻断 `api.anthropic.com` 时，正常推理可用但 `/fast` 可能报网络错误。
  - **WebFetch 域名安全检查**默认直接请求 `api.anthropic.com`。若只允许访问网关或云厂商端点，可在 `settings.json` 中设置 `"skipWebFetchPreflight": true` 关闭预检。

### 跨协议桥接的常见误区

客户端说话的格式取决于客户端配置，与网关后端实际对接哪家云厂商无关：

- 客户端只配置 `ANTHROPIC_BASE_URL` 时，Claude Code 会把网关当成原生 Claude API，发送完整的 beta 特性、自适应思考（adaptive reasoning）、`effort`、`output_config` 与 `context_management` 字段。如果网关后端把请求转给 Amazon Bedrock 或 Google Cloud Agent Platform 却没做协议桥接，上游会直接返回 `400`。
- 如果后端本来就是 Bedrock 或 Agent Platform，优先让网关直接暴露对应云厂商协议，客户端改用 `CLAUDE_CODE_USE_BEDROCK=1` + `ANTHROPIC_BEDROCK_BASE_URL`（或 `VERTEX` 对应变量），Claude Code 会自动收敛到该平台支持的字段子集。
- 当客户端遇到不认识的自定义模型别名（gateway alias）时：
  - **上下文窗口**：自 v2.1.323 起默认按 1M token 估算，真实窗口不同时需显式配置窗口大小。
  - **能力映射**：通过分发给开发者的 `settings.json` 中的 `modelOverrides` 将原生 Anthropic 模型 ID 映射到网关别名；`ANTHROPIC_DEFAULT_*_MODEL_SUPPORTED_CAPABILITIES` 仅在 `CLAUDE_CODE_USE_BEDROCK` / `VERTEX` / `FOUNDRY` / `MANTLE` 模式下有效，在 `ANTHROPIC_BASE_URL` 网关下不起作用。

---

## 二、请求头与响应头透传契约

### 1. 请求头：开放列表原则

Claude Code 每个版本都可能新增 `anthropic-beta` 值、请求体字段或 `anthropic-*` / `x-claude-code-*` 请求头。对接 Anthropic 格式上游时，**应整类透传 `anthropic-*` 请求头与请求体字段，禁止按当日抓包结果写死白名单**。

| 请求头 | 网关处理方式 | 说明 |
|---|---|---|
| `Authorization` / `x-api-key` | 网关消费（直通 claude.ai 登录时透传 `Authorization`） | 按客户端凭据变量二选一或同时携带；启用公司账号登录后，`Authorization` 携带公司登录令牌 |
| `anthropic-version` | **必须原样透传** | 当前为 `2023-06-01`（Bedrock/Agent Platform 请求体里的 `anthropic_version` 为厂商方言字符串，值不同） |
| `anthropic-beta` | **必须原样透传** | 逗号分隔的能力开关。使用 claude.ai 登录时还包含 OAuth 能力标记，被剥离会直接返回 `401` |
| `anthropic-workspace-id` | 上游为 Claude Platform on AWS 时**必须透传** | 该平台要求每次请求携带工作区 ID |
| `x-claude-code-session-id` | 网关可消费（用于账单聚合与日志追踪） | 当前会话唯一 ID，无需解析请求体即可按会话汇总请求 |
| `x-claude-code-agent-id` | 网关可消费 | 子代理（Subagent）ID，仅在会话内派生的子代理请求中出现；Agent Team 成员跨重连复用稳定名称 ID，但仅标识代理，不能当用户 ID |
| `x-claude-code-parent-agent-id` | 网关可消费 | 嵌套子代理场景下标识父级代理 ID |

### 2. 网关路由提示头（v2.1.273+）

如果网关需要区分主对话、子代理、压缩请求，或做缓存清理与调度优化，可开启路由提示头。直连官方 API 默认发送；走自定义 `ANTHROPIC_BASE_URL` 或第三方云平台时默认关闭（防止严格校验未知头的代理报错），需在客户端配置：

```json
{
  "env": {
    "CLAUDE_CODE_GATEWAY_HINT_HEADERS": "1"
  }
}
```

设为 `"0"` 可在所有连接（包括直连）上禁用。所有值均为可打印 ASCII，不包含提示词正文或文件内容：

| 路由提示头 | 含义与用途 |
|---|---|
| `x-claude-code-request-class` | 每次请求均携带，取值为 `main`、`subagent`、`workflow`、`compaction`、`auxiliary`（标题/分类器/摘要等辅助请求） |
| `x-claude-code-agent-type` | 仅子代理自身轮次携带：内置类型为 `Explore`/`Plan`/`general-purpose` 等，自定义为 `custom`，团队成员为 `teammate`，分叉为 `fork`（不发送用户自定义名称） |
| `x-claude-code-compaction` | 仅在执行压缩摘要请求时携带，取值为 `auto`（含交互终端空闲压缩）、`manual`（`/compact`）、`reactive`（超长报错触发） |
| `x-claude-code-context-compacted` | 压缩完成后在**下一条主对话请求上仅出现一次**，取值同上；网关可据此释放已失效的旧前缀缓存键 |
| `x-claude-code-prev-tool-durations` | 上一轮工具执行耗时，格式 `<name>=<ms>;<name>=<ms>`（如 `Bash=742;Read=9`），最多 32 项、上限 4 KB，工具名做百分号编码；缺失不代表未跑工具 |
| `x-claude-code-prompt-id` | 随机 UUID（v2.1.283+），同一条用户提问触发的主轮次与子代理轮次共享该值，便于按单次提问核算成本 |

### 3. 响应头与错误体要求

| 响应头 / 内容 | 网关处理要求 | 破坏后的后果 |
|---|---|---|
| `content-type` | Anthropic 流式返回 `text/event-stream`；Bedrock 流式原样返回 `application/vnd.amazon.eventstream` | Bedrock 流被转成 SSE 或改写 `Content-Type` 后客户端无法解析直接失败 |
| `retry-after` | 返回**整数秒**，不要返回 HTTP 日期格式 | 客户端至少等待该秒数后重试；在非 `CLAUDE_CODE_RETRY_WATCHDOG` 会话下，值大于 `60` 会立刻放弃重试并抛错 |
| `x-should-retry` | 原样透传上游的 `true` / `false` | 影响客户端判断失败请求是否可自动重试 |
| `anthropic-ratelimit-unified-*` | 每次响应原样透传 | 客户端据此展示订阅套餐用量，并在 `429` 时区分「套餐额度耗尽」与「临时限流」 |
| **上游错误响应体（4xx/5xx JSON）** | **原样透传，不要套自定义壳改写文案** | 见第四节：客户端依赖上游原始报错文案或 `capability_rejected:` 标记触发自动降级重试 |

---

## 三、System Prompt 归因块与缓存兼容

Claude Code 会在 `system` 数组最前面附加一个短小的归因块（attribution block），包含客户端名称、版本与会话指纹。官方 `api.anthropic.com` 会按位置剥离第一个系统块，不影响官方 Prompt Caching；但其他上游或自建缓存层会按原样收到它。

网关处理 `system` 字段必须遵守三条规则：

1. **保持 `system` 数组顺序与结构不变**：在前面插入其他系统块或重排顺序，会导致官方无法按位置剥离，归因块进入模型上下文并改变缓存键。
2. **禁止把 `system` 数组拼接成单个字符串**：一旦归因块与后续系统提示词合并成同一个块，官方端点会把以归因头开头的整个合并块全部剥离，导致整段系统提示词丢失。
3. **网关必须改写 `system` 或使用旧版本客户端时，在客户端关闭归因块**：
   - 自 **v2.1.181** 起，走自定义 `ANTHROPIC_BASE_URL` 时归因块在同一会话内保持稳定，基于完整请求体做缓存的网关无需关闭即可正常命中。
   - **v2.1.181 之前**归因块每轮变化，会打碎前缀缓存；或者网关需要对 `system` 做重排/改写时，在客户端设置：

```bash
export CLAUDE_CODE_ATTRIBUTION_HEADER=0
```

> [!NOTE]
> `CLAUDE_CODE_ATTRIBUTION_HEADER=0` 用于兼容网关与第三方缓存，并非隐私开关。自 v2.1.346 起，关闭归因块也会同步省略请求体 `metadata.user_id` JSON 中的 `cc_entrypoint` 字段。直连 `api.anthropic.com` 且未使用 profile/federation 凭据时，auto mode 分类器请求仍会保留归因块（v2.1.229 引入的保护，防止直连分类器被拒）；走自定义网关或第三方云厂商时，`=0` 会连同分类器请求一并移除。

---

## 四、特性透传故障速查、自动重试与降级开关

### 1. Header 与 Body 配对破坏对照表

凡是「beta 请求头 + 请求体字段」成对出现的能力，网关如果剥离请求头却放行请求体（或为做审计而改写请求体），都会直接触发 `400`：

| 特性 | 请求头与字段配对 | 破坏后的典型症状 | 解决方式 |
|---|---|---|---|
| 自适应思考（Adaptive reasoning） | 无 beta 头；对 Opus 4.6 / Sonnet 4.6 / Haiku 5.5 / Fable 5 及更新模型与未识别别名发送 `thinking: {"type": "adaptive"}` | 上游不支持时返回 `400`（提及 `thinking` 或 `adaptive`） | 升级上游；Opus 4.6 / Sonnet 4.6 可设 `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1` |
| 上下文管理（Context management） | beta 头 + `context_management` 字段 | `400`：`Extra inputs are not permitted`（常见于转发至 Bedrock） | 同时透传；或设 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`（v2.1.304+ 客户端可自动去字段重试） |
| 扩展上下文与交错思考 | 仅 `anthropic-beta` 头 | 不报错，但能力静默失效 | 原样透传 `anthropic-beta` |
| Beta 工具字段 | 工具类 beta 头 + `strict` / `defer_loading` 等 schema 字段 | `400` 报工具 schema 未知字段 | 同时透传；或设 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`（v2.1.305+ `defer_loading` 会自动回退为全量加载 MCP 工具） |
| `effort` 与结构化输出 | 各自 beta 头 + `output_config` 字段（含 `effort`、`format`、`task_budget`） | `400`：`output_config: Extra inputs are not permitted` | 同时透传；仅禁用结构化输出可设 `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS=1`（v2.1.288+） |
| 会话中系统消息 | 无 beta 头；对 Opus 4.8 及更新模型和未识别别名在 `messages` 中发送 `role: "system"` | `400`：`Unexpected role "system"` | 客户端自动改为 `user` 消息重试；旧模型别名通过 `modelOverrides` 声明真实型号 |
| 按轮次调整 `effort` | beta 头 + `role: "system"` 条目上的 `output_config.effort`（内容块可能为空） | 网关剥离字段后触发 `400`：`messages.N: system content must contain at least one block` | 同时透传，或设 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` |
| Auto mode 服务端安全审查 | `anthropic-beta: dangerous-tool-use-2026-09-03` + 请求体 `safeguards` + 响应 `safeguard_results` | 丢弃字段或改写 `tool_use` ID 后回退为客户端分类器，或直接拒批并提示无安全裁决；带 `safeguards` 的请求体可能增大约 1 MB，过小的网关 body 限制会报 `Request too large` | 原样透传请求头、请求体、响应 `safeguard_results` 与 `tool_use` ID，并放宽请求体大小限制 |
| Prompt Caching | 无 beta 头；在 `system` 与 `messages` 块上附加 `cache_control` | 不报错，但每轮全部按未缓存输入计费 | 原样透传 `cache_control`，不要把数组块压平为纯字符串 |

### 2. 为什么网关严禁改写上游 400 错误体

当上游拒绝某项能力时，现代版本 Claude Code 会匹配原始 400/422 错误文案，自动去掉不兼容字段重试一次并在后续请求中记住降级结果：

- `thinking.type` 不支持 `enabled` 或 `adaptive`：自动切换另一种类型重试并保持至退出（v2.1.121+）。
- `messages` 中的 `role: "system"` 被拒：自动迁移到 `user` 消息重试；若仅其上的 `cache_control` 被拒，自动将缓存断点移至最后一条非 system 消息。
- 思考签名被拒（含 `bound to a different conversation`）：自动剔除历史思考块并重试。注意：该报错通常意味着网关改写了 `system`、`tools` 或历史 `messages`，破坏了 preserved thinking 前缀校验。
- `advisor` 工具（如 `Input tag 'advisor_20260301'`，v2.1.280+）、`context_management`（v2.1.304+）、`output_config.effort` 或 `effort-2025-11-24`（v2.1.310+）、其他可识别 `anthropic-beta` 值（v2.1.314+）被拒：匹配原始报错（或网关注入的 `capability_rejected: beta_header:<值>` 标记）后自动剥离重试。
- **网关吞掉原始文案时的探测重试**：遇到无法识别的 400/422 且请求携带历史 `thinking` 块时，客户端会先原样重试一次，失败后再去掉历史 `thinking` 块重试一次。若网关因自身内容审核故意拒绝请求、不希望产生这两次探测重试，可在 v2.1.334+ 客户端设置 `CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE=1`。

### 3. `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 的生效边界

网关或后端无法完整透传实验性 beta 特性时，在 `~/.claude/settings.json` 中启用该开关是最直接的兼容手段：

```json
{
  "env": {
    "CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"
  }
}
```

| 行为 | 具体包含的字段与能力 |
|---|---|
| **会被关闭** | `context_management` 及对应 beta 头；`strict`、`defer_loading` 等 beta 工具字段（保留标准 `name`/`description`/`input_schema`/`cache_control`）；`output_config.format`（v2.1.287+）；`output_config.task_budget`；MCP Tool Search（改为全量加载，除非托管配置显式覆写） |
| **仍会保留** | 扩展上下文、交错思考、顶层 `output_config.effort` 及对应 beta 头；自适应思考 `thinking` 字段；会话中 `role: "system"` 消息；已启用状态下的 auto mode `safeguards` 审查；订阅登录所需的 OAuth beta 头；用户通过 `ANTHROPIC_BETAS` / `CLAUDE_CODE_EXTRA_BODY` 手动添加的内容 |

### 4. 网关模型发现（`/v1/models`）与排障

通过 `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` 开启后，Claude Code 启动时会向 `ANTHROPIC_BASE_URL` 发起 `GET /v1/models?limit=1000`，将发现的模型并入 `/model` 选择器并缓存至 `~/.claude/cache/gateway-models.json`（受 `CLAUDE_CONFIG_DIR` 影响）。

容易踩坑的 5 条硬规则：

1. **只对纯 `ANTHROPIC_BASE_URL` 生效**：只要设置了任意 `CLAUDE_CODE_USE_*` 云厂商变量，或指向 `api.anthropic.com`，都不会触发模型发现。
2. **默认 3 秒超时且禁止任何重定向**：哪怕是 `http://` 到 `https://` 的 301/302 重定向也会直接判定失败（防止凭据泄露）。网关响应较慢时，v2.1.269+ 可设 `CLAUDE_CODE_GATEWAY_MODEL_DISCOVERY_TIMEOUT_MS` 调大超时。
3. **凭据头与 `ANTHROPIC_CUSTOM_HEADERS` 限制**：v2.1.248+ 会同时发送解析到的 `Authorization` 与 `x-api-key`；但如果凭据只写在 `ANTHROPIC_CUSTOM_HEADERS` 里而未配置标准凭据变量，Claude Code 会直接跳过发现并在 `claude --debug` 日志记录 `[gatewayDiscovery] skipped`。
4. **名称过滤规则**：仅保留 `id` 中（不区分大小写）包含 `claude` 或 `anthropic` 子串的模型（v2.1.223 起支持如 `vertex_ai/claude-sonnet-4-6` 这种带前缀的 ID，此前只匹配前缀）。
5. **不受非必要流量开关影响**：v2.1.257+ 起，即使设置了 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`，模型发现仍会正常执行。

排查网关模型发现是否正常，可用 `curl` 模拟客户端请求：

```bash
curl -i --max-time 3 \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  "$ANTHROPIC_BASE_URL/v1/models?limit=1000"
```

确认返回 HTTP `200`（无 30x 跳转），响应体为 `{"data": [{"id": "...", "display_name": "...", "description": "..."}]}`，且 `id` 包含 `claude` 或 `anthropic`。

---

## 五、流式传输要求与四大空闲超时看门狗

### 1. 网关流式中继的 3 条底线

- **严禁整包缓冲（No Buffering）**：网关必须逐事件转发 SSE，等到上游生成完毕再一次性返回会让客户端假死并触发超时。
- **保留完整终止事件**：客户端期望按顺序收到最后的 `message_delta` 和 `message_stop`。内容块已开始但在最终 `message_delta` 前提前结束连接，会被判定为连接中断并触发重试或不完整警告。
- **必须透传 SSE `ping` 保活事件**：长思考暂停期间，上游发出的 SSE `ping` 可能是线路上唯一的字节。网关若过滤或缓存 `ping`，会在思考尚未完成时直接触发字节级看门狗断流（将无 `ping` 的 Bedrock 二进制流转译为 SSE 的网关需自行补发 `ping`）。

### 2. 四大独立空闲超时定时器

Claude Code 运行 4 个独立定时器中止卡死流，具体默认时长与适用范围如下：

| 定时器 | 触发条件 | 生效连接 | 默认超时 |
|---|---|---|---|
| 首字节截止（First-byte deadline） | 发出请求后一直未收到响应头 | 直连 Anthropic API、Claude Platform on AWS（含经 HTTPS 代理）；**不运行于自定义 `ANTHROPIC_BASE_URL` 网关**（Bedrock 需设 `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1`） | 直连 180 秒；AWS/Bedrock 300 秒，且每 32 KB 请求体额外加 1 秒 |
| 事件级看门狗（Event-level watchdog） | 未解析到任何响应事件（非 Bedrock 连接上收到 `ping` 等字节可有限延长，约 5 分钟或按 15 秒 ping 计总计约 12.5 分钟） | 所有厂商与网关 | 300 秒 |
| 字节级看门狗（Byte-level watchdog） | 线路上无任何字节（含 SSE `ping`）到达 | 直连 Anthropic API、Claude Platform on AWS、自定义 `ANTHROPIC_BASE_URL` 网关（Bedrock 需手动开启） | 直连 180 秒；自定义网关与 AWS 均为 **300 秒** |
| 响应体空闲超时（Body idle timeout） | 无字节到达（含等待响应头阶段） | 除上述启用字节级看门狗以外的连接（除非 `API_FORCE_IDLE_TIMEOUT` 改写） | 5 分钟 |

网关响应较慢或长推理频繁断流时的调优变量：

```json
{
  "env": {
    "API_TIMEOUT_MS": "120000",
    "CLAUDE_STREAM_IDLE_TIMEOUT_MS": "600000",
    "CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS": "180000"
  }
}
```

关键边界说明：

- **`API_TIMEOUT_MS`**：仅限制等待响应头（及非流式请求）的时长，不限制流式传输总时长。在自定义 `ANTHROPIC_BASE_URL` 网关下默认没有首字节截止定时器，若希望无响应请求早于 5 分钟快速重试，可将该值设为小于 `300000` 的正整数，但必须大于正常最长等待响应头的时间。
- **`CLAUDE_STREAM_IDLE_TIMEOUT_MS`**：同时设置事件级与字节级看门狗；低于 5 分钟的值会被自动拉高到 5 分钟，字节级看门狗上限为 30 分钟。自 v2.1.328 起，设为大于 5 分钟也会同步拉长响应体空闲超时（上限 30 分钟）。
- **`CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS`**：单独控制字节级看门狗，合法范围 10 秒至 30 分钟，优先级高于 `CLAUDE_STREAM_IDLE_TIMEOUT_MS`。
- **开关控制**：`CLAUDE_ENABLE_STREAM_WATCHDOG`、`CLAUDE_ENABLE_BYTE_WATCHDOG`、`API_FORCE_IDLE_TIMEOUT` 均支持设为 `1` 或 `0` 显式开关（将 `CLAUDE_ENABLE_BYTE_WATCHDOG=0` 也会关闭首字节截止）。

---

## 六、企业代理、自定义 CA 证书与 mTLS 配置

### 1. HTTP/HTTPS 代理配置

Claude Code 读取标准代理环境变量，按 `https_proxy` -> `HTTPS_PROXY` -> `http_proxy` -> `HTTP_PROXY` 顺序取第一个生效值：

```bash
export HTTPS_PROXY="http://proxy.example.com:8080"
export NO_PROXY="localhost,127.0.0.1,192.168.1.1,example.com,.example.com"
```

4 个高频注意事项：

1. **不支持 SOCKS 代理**：`socks5://` / `socks5h://` 代理不可用，需通过本地 HTTP 代理中转。
2. **必须写完整协议前缀**：尽管 v2.1.327+ 在非 TTY 启动（Desktop/SDK/cron）下可能放行缺省 `http://` 的值，但常规配置一律应写完整 URL（如 `http://proxy.example.com:8080`），避免解析报错直接中止启动。
3. **WebSocket 回环免配置**：发往 `localhost`、`::1`、`127.0.0.0/8` 的 WebSocket 连接默认不走代理，无需额外写入 `NO_PROXY`。
4. **高级代理认证**：基础认证可写为 `http://user:pass@proxy.example.com:8080`（避免硬编码明文密码进脚本）；若企业代理要求 NTLM 或 Kerberos，官方建议改为前置 LLM 网关。

### 2. 自定义 CA 与 TLS 审查代理

默认情况下，Claude Code 同时信任内置 Mozilla CA 与操作系统证书库（原生安装器内置支持；npm 安装需 Node.js >= 22.15，旧版 Node 仅读内置 CA 与 `NODE_EXTRA_CA_CERTS`）。

| 场景 | 推荐配置 |
|---|---|
| 企业自签 CA 未导入系统证书库 | `export NODE_EXTRA_CA_CERTS=/path/to/corp-ca.pem` |
| 仅信任内置 Mozilla CA 或仅信任系统 CA | `export CLAUDE_CODE_CERT_STORE=bundled` 或 `system`（默认 `bundled,system`） |
| 企业 TLS 审查代理无法正确处理 gzip 压缩请求体 | `export CLAUDE_CODE_GZIP_REQUEST_BODIES=0`（关闭 API、遥测与 artifact 上传的请求体压缩） |

### 3. mTLS 客户端证书与无重启热轮换

```bash
export CLAUDE_CODE_CLIENT_CERT=/path/to/client-cert.pem
export CLAUDE_CODE_CLIENT_KEY=/path/to/client-key.pem
# 私钥加密时可选：
export CLAUDE_CODE_CLIENT_KEY_PASSPHRASE="your-passphrase"
```

- **热轮换机制（v2.1.232+）**：原路径替换证书和私钥文件后，Claude Code 不会监听文件系统事件，而是在应用托管设置更新时、或 API 请求遇到连接重置 / TLS 握手失败时自动重新读取并重试（避免半写入错配时会保留旧对）。若网关对旧证书返回的是 HTTP 错误而非断连/握手拒绝，仍需重启会话。
- **OTLP 遥测例外**：遥测导出器在首次使用时锁定证书，证书轮换后需重启 Claude Code 才能向监控收集器发送数据。
- **关闭失败重载**：如不希望连接错误触发自动重读，可设 `CLAUDE_CODE_DISABLE_MTLS_RELOAD_ON_STALE_CONNECTION=1`。

### 4. 配置放在哪里才能覆盖后台代理与全场景

不同运行入口读取网络变量的规则不同，容易出现「终端正常、后台任务全挂」的情况：

| 运行场景 | 变量生效规则 |
|---|---|
| 后台 Agent（`claude agents` / `--bg` / `/background`） | 共享单个常驻 supervisor 进程，只继承首次冷启动它的那个终端环境。**代理、CA、mTLS 必须写入 `~/.claude/settings.json` 或托管配置的 `env` 块**，不要只靠 shell `export` |
| 远程 MCP 登录（`claude mcp login`） | 读取 shell、`~/.claude/settings.json` 或托管配置中的代理/CA/mTLS 变量，**不读取**项目级 `.claude/settings.json` 或 `settings.local.json` |
| Anthropic 托管云端会话（Cloud sessions） | 忽略设置文件 `env` 块中的代理变量以及 `CLAUDE_CODE_CLIENT_*`、`NODE_EXTRA_CA_CERTS`、`NODE_TLS_REJECT_UNAUTHORIZED`、`CLAUDE_CODE_OAUTH_SCOPES` |
| Claude Desktop（托管第三方厂商连接，v2.1.217+） | 仅接受托管配置或 `~/.claude/settings.json`，忽略仓库级配置；若启动环境已设同名变量，可能覆盖设置文件 |
| 企业启动器包装（Corporate launcher） | 后台进程按固定路径拉起而非查 `PATH`，需在配置中设置 `processWrapper` 或 `CLAUDE_CODE_PROCESS_WRAPPER`，变更后执行 `claude daemon stop --any` 重启 supervisor |

### 5. 放行域名清单（受限内网防火墙）

纯自定义网关场景下，模型流量发往你的网关；但以下常用能力涉及官方或外部域名，按实际需求放行或关闭：

| 域名 | 用途与关闭方式 |
|---|---|
| `api.anthropic.com` | 直连 API、WebFetch 域名安全预检（可用 `skipWebFetchPreflight: true` 关闭）、Fast Mode 检测 |
| `claude.ai`、`claude.com`、`platform.claude.com`、`sso.claude.com` | 账号登录、OAuth 令牌刷新与企业 SSO（纯网关 Key 模式不需要） |
| `downloads.claude.ai` / `registry.npmjs.org` | 原生安装器与自动更新 / npm 安装、npx MCP 与 npm 插件 |
| `github.com` / `api.github.com` / `raw.githubusercontent.com` | 插件市场克隆（设 `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` 强制走 HTTPS）、PR 状态检查、`/release-notes` 更新日志 |
| `mcp-proxy.anthropic.com` | claude.ai 账号自带 MCP 连接器（可用 `ENABLE_CLAUDEAI_MCP_SERVERS=false` 或 `"disableClaudeAiConnectors": true` 关闭） |
| `http-intake.logs.us5.datadoghq.com`、`browser-intake-us5-datadoghq.com` | 可选运行遥测与错误上报（设 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 或 `DISABLE_TELEMETRY=1` 可同时关闭） |

---

## 七、配置核验与排障命令

修改网关协议、代理或证书配置后，按以下三步确认生效：

### 1. 检查会话内状态面板

在交互式会话中运行 `/status`，重点核对四行：

- **Proxy**：显示当前生效的代理 URL；若格式无法解析会标明无效并忽略。
- **mTLS client cert / mTLS client key**：仅在文件成功加载时才出现；缺失说明读取失败。
- **Additional CA cert(s)**：仅展示 `NODE_EXTRA_CA_CERTS` 路径而不校验文件内容，必须配合下一步调试日志确认。
- **Auto mode server**（使用 auto mode 时，建议 v2.1.345+，避开存在网关兼容缺陷的 v2.1.347）：首次提问前后对比状态，若对话后变为 `Disabled` 或 `Not reaching this session`，对比网关两侧日志检查 `safeguards`、`safeguard_results` 与 `tool_use` ID 是否被改写。

### 2. 用调试日志确认证书加载与发现结果

```bash
claude --debug --debug-file /tmp/claude-net-debug.txt
```

在日志文件中检索关键确认行：

```bash
grep -E "CA certs:|mTLS:|Failed to (read|load)|gatewayDiscovery|reloaded rotated mTLS" /tmp/claude-net-debug.txt
```

正常加载时应看到：

```text
CA certs: Appended extra certificates from NODE_EXTRA_CA_CERTS (/etc/ssl/certs/corp-ca.pem)
mTLS: Loaded client certificate from CLAUDE_CODE_CLIENT_CERT
mTLS: Loaded client key from CLAUDE_CODE_CLIENT_KEY
```

热轮换生效时可见 `Stale connection — reloaded rotated mTLS client material`（通过托管设置更新触发重载时不打印该行）。

### 3. 最小化端到端流式验证

绕过 Claude Code 直接用 `curl` 验证网关是否透传 SSE 事件、保留终止事件与 `usage` 字段：

```bash
curl -N -i "$ANTHROPIC_BASE_URL/v1/messages?beta=true" \
  -H "Content-Type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  -d '{
    "model": "claude-sonnet-5-5",
    "max_tokens": 64,
    "stream": true,
    "messages": [{"role": "user", "content": "Reply with OK"}]
  }'
```

重点检查 4 项输出：

1. 响应头包含 `content-type: text/event-stream`；
2. 事件逐块实时打印，没有卡到结束才整包吐出；
3. 末尾完整包含 `event: message_delta` 与 `event: message_stop`；
4. 若发生限流或 400 错误，确认响应头带整数秒 `retry-after` 且错误 JSON 保留上游原始描述。

---

## 参考文档

- [Claude Code gateway compatibility guide](https://code.claude.com/docs/en/llm-gateway-protocol)
- [Enterprise network configuration](https://code.claude.com/docs/en/network-config)
- [Connect Claude Code to an LLM gateway](https://code.claude.com/docs/en/llm-gateway-connect)
- [Environment variables](https://code.claude.com/docs/en/env-vars)
- [Messages API](https://platform.claude.com/docs/en/api/messages)
