# Claude Code OpenTelemetry 监控、指标事件与审计实战指南

内置的 `/usage` 和自定义状态栏只能看到单台机器上的当前会话。在多人协作、CI 批量跑任务，或者接入自定义网关与第三方云平台时，想要实时汇总每个人的 Token 消耗、缓存命中率、工具执行耗时、报错重试情况和安全审计日志，最直接的做法是开启 Claude Code 原生支持的 OpenTelemetry（OTel）导出。

本文基于 Claude Code 官方文档编写（环境变量、指标、事件、Span 字段与版本行为截至 **2026 年 12 月**），覆盖接入配置、指标与事件口径、分布式追踪透传、团队归因、隐私开关及高频排障。

> 说明：本文针对 Claude Code 客户端遥测；若要监控直接调用 Claude API 的应用，需使用平台侧 OpenTelemetry 方案。另外，客户端估算费用默认按官方目录价计算，仅供观测参考，正式结算仍以账单为准。

---

## 一、5 分钟快速接入与常见导出组合

Claude Code 支持三类 OTel 信号：

1. **Metrics（指标）**：时序计数数据，默认每 `60000 ms`（60 秒）导出一次。
2. **Logs / Events（日志与结构化事件）**：每次请求、报错、工具决策与结果记录，默认每 `5000 ms`（5 秒）导出一次。
3. **Traces（分布式追踪，Beta）**：将一次用户提问下的 LLM 请求、权限等待、工具执行和子代理调用串成完整调用链，默认每 `5000 ms` 导出一次。

### 1. 本地终端秒级验证（Console 导出）

先不用搭 Collector，直接在当前终端把指标打到控制台，确认采集链路正常：

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=console
export OTEL_METRIC_EXPORT_INTERVAL=1000
claude
```

### 2. OTLP 导出到 Collector（gRPC 或 HTTP）

```bash
# 1. 开启遥测（必需）
export CLAUDE_CODE_ENABLE_TELEMETRY=1

# 2. 按需选择导出器，多项用逗号分隔；填 none 关闭对应信号
export OTEL_METRICS_EXPORTER=otlp       # 可选: otlp, prometheus, console, none
export OTEL_LOGS_EXPORTER=otlp          # 可选: otlp, console, none

# 3. 配置 OTLP 协议与端点
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317

# 4. 鉴权头（按需设置）
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer your-token"

# 5. 调试时可调短导出周期，生产环境建议恢复默认值
export OTEL_METRIC_EXPORT_INTERVAL=10000  # 默认 60000 ms
export OTEL_LOGS_EXPORT_INTERVAL=5000     # 默认 5000 ms

claude
```

协议默认值说明（Claude Code v2.1.323+）：当 `OTEL_EXPORTER_OTLP_ENDPOINT` 是合法的 `http://` 或 `https://` 地址时，未设置 `OTEL_EXPORTER_OTLP_PROTOCOL` 默认走 `http/protobuf`。如果接入的是 gRPC 端点（例如 `http://localhost:4317`），必须显式设为 `grpc`。对于 `http/protobuf` 与 `http/json`，Claude Code 每次导出都会携带 `Content-Length` 请求头。

### 3. Prometheus 本地拉取与多端点分流

**仅开 Prometheus 拉取**（默认监听 `http://localhost:9464/metrics`）：

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=prometheus
```

注意：当 `OTEL_METRICS_EXPORTER` **只**设为 `prometheus` 时，Claude Code 会省略指标上的 `USD`、`tokens`、`s` 单位字符串，以保持 Prometheus 文本格式合法；如果同时写 `otlp,prometheus`，则会保留单位。

**指标进时序库、日志事件进 SIEM 分流**（按信号覆盖端点和协议，请求头与通用 `OTEL_EXPORTER_OTLP_HEADERS` 合并）：

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp

export OTEL_EXPORTER_OTLP_METRICS_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://metrics.example.com:4318/v1/metrics
export OTEL_EXPORTER_OTLP_LOGS_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://logs.example.com:4317
```

### 4. 如何验证数据已送达

- **验证指标**：启动会话后，在后端检查 `claude_code.session.count` 是否加 1。
- **验证日志事件**：发一条提问后，检查是否收到 `claude_code.user_prompt` 事件。
- **无数据时排查**：用 `claude --debug-file /tmp/cc-otel.log` 启动并搜索 `[3P telemetry]`。日志里出现的 `[Anthropic telemetry]` 是官方自身运维遥测，和你的 OTel 导出器无关，不要混为一谈。

---

## 二、核心指标（Metrics）与关键事件（Events）

### 1. 8 个内置指标速查

Meter 名称固定为 `com.anthropic.claude_code`，所有指标默认携带标准属性（会话、账号、终端类型等）：

| 指标名 | 含义 | OTel 单位 | 关键独有属性 |
|---|---|---|---|
| `claude_code.session.count` | 启动的会话次数 | 无 | `start_type`（`fresh`、`resume`、`continue`、`agents_view`；统计对话会话时应排除 `agents_view`） |
| `claude_code.token.usage` | Token 消耗量 | `tokens` | `type`（`input`、`output`、`cacheRead`、`cacheCreation`）、`model`、`query_source`、`speed`、`effort`、`agent.name`、`skill.name`、`plugin.name`、`mcp_server.name` |
| `claude_code.cost.usage` | 估算费用 | `USD` | 同 `token.usage`（无 `type`）；`query_source` 取值含 `main`、`subagent`、`auxiliary`、`plugin_model_complete`、`plugin_model_classify` |
| `claude_code.lines_of_code.count` | 修改的代码行数 | 无 | `type`（`added`、`removed`）、`model` |
| `claude_code.commit.count` | 创建的 Git 提交数 | 无 | 仅标准属性（按模型归因需按 `session.id` 关联且限定 `query_source="main"`） |
| `claude_code.pull_request.count` | 创建的 PR / MR 数 | 无 | 仅标准属性（涵盖 Shell 命令与 MCP 工具创建） |
| `claude_code.code_edit_tool.decision` | `Edit`/`Write`/`NotebookEdit` 权限决策数 | 无 | `tool_name`、`decision`（`accept`/`reject`）、`source`、`language` |
| `claude_code.active_time.total` | 实际活跃时长（不含空闲） | `s` | `type`（`user` 为输入阅读，`cli` 为工具执行与模型响应） |

### 2. 映射到 OpenTelemetry GenAI 规范的 Token 口径差异

Claude Code 直接按 Anthropic API 响应体的 `usage` 字段上报，`claude_code.token.usage` 的 `input` 分项以及事件/Span 中的 `input_tokens` **都不包含缓存读写 Token**。

如果你的看板遵循 OpenTelemetry GenAI 语义规范（要求 `gen_ai.usage.input_tokens` 包含缓存 Token），需要手动换算：

- **总输入 Token（`gen_ai.usage.input_tokens`）**：
  - 指标口径：`type="input"` + `type="cacheRead"` + `type="cacheCreation"`
  - 事件/Span 口径：`input_tokens + cache_read_tokens + cache_creation_tokens`
- **缓存读**：`cache_read_tokens` 对应 `gen_ai.usage.cache_read.input_tokens`
- **缓存写**：`cache_creation_tokens` 对应 `gen_ai.usage.cache_write.input_tokens`（旧版规范名为 `gen_ai.usage.cache_creation.input_tokens`）

另外，`claude_code.token.usage` 的 `cacheCreation` 把 5 分钟与 1 小时缓存写合并计数；要区分两种 TTL 的缓存写入量，需要读 `claude_code.api_request` 事件中的 `cache_creation_5m_tokens` 和 `cache_creation_1h_tokens`（v2.1.300+）。

### 3. 核心事件（Events）与串联主键

事件通过 `OTEL_LOGS_EXPORTER` 导出，除了标准属性外，还附带用于高基数追踪的关联字段（不会挂在指标上）：

| 关联字段 | 作用与注意事项 |
|---|---|
| `prompt.id` | UUID v4，把一次用户提问触发的所有 `api_request`、`tool_decision`、`tool_result` 串起来 |
| `request_id` | 服务端响应头 `request-id`（无该头时自 v2.1.282 起回退读 Bedrock 的 `x-amzn-requestid`），串联 API 事件、工具调用与回复 |
| `client_request_id` | 客户端生成的 `x-client-request-id`，在超时或断连导致没有服务端 `request_id` 时仍可对齐请求与报错 |
| `tool_use_id` | 单次工具调用 ID，可把 `tool_decision`、`tool_result`、Trace Span 与 Hook 负载对齐 |
| `agent_id` / `parent_agent_id` | 子代理标识与父级代理标识（事件支持自 v2.1.310 起），主会话为空 |
| `workflow.run_id` / `workflow.name` | 动态工作流运行 ID（前缀 `wf_`）与名称 |
| `event.sequence` | 单进程从 0 递增的排序号；`/clear` 不重置，恢复会话后会按新进程重新编号，排序应以 `event.timestamp` 为主、`event.sequence` 破平局 |

最常用的审计与观测事件如下：

| 事件名 | 触发时机 | 重点关注属性 |
|---|---|---|
| `claude_code.user_prompt` | 提交提问或排队消息注入 | `prompt_length`、`command_name`、`command_source`、`delivery.mode`（排队插入为 `mid_turn`，v2.1.324+）；开启内容采集后同时写 `prompt` 与 `prompt_text`（v2.1.287+） |
| `claude_code.api_request` | 收到 API 响应（含 v2.1.349+ 补录的取消/失败与后台检查） | `model`、`cost_usd`、`cost_usd_micros`（整数微美元）、`duration_ms`、`ttft_ms`（v2.1.268+，首事件延迟）、4 类 Token、`cache_creation_5m_tokens`/`1h_tokens`、`request_status`（`cancelled`/`failed`）、`query_source`、`effort`、`speed` |
| `claude_code.api_error` | API 请求**耗尽所有重试**后失败 | `status_code`、`error`、`attempt`、`duration_ms`、`request_id`、`client_request_id`；默认 `CLAUDE_CODE_MAX_RETRIES=10`（上限 15），耗尽时 `attempt` 通常为 11，但流式断连重发会把 `attempt` 重置为 1 |
| `claude_code.api_refusal` | 响应流返回 `stop_reason: "refusal"` | `server_fallback_hop`、`has_category`、`category`（`cyber`/`bio`/`frontier_llm`/`reasoning_extraction`/`general_harms`）；此类拒答走正常流响应，**不触发** `api_error` |
| `claude_code.tool_decision` | 工具权限做出允许或拒绝决定 | `tool_name`、`tool_source`（`builtin`/`mcp`/`sdk_host_builtin_mcp`）、`decision`、`source`（`config`/`hook`/`user_permanent`/`user_temporary`/`user_abort`/`user_reject`）、`permission_mode`、`classifier_verdict`（`allow`/`block`/`no_verdict`/`unavailable`，v2.1.301+） |
| `claude_code.tool_result` | 工具执行完成（被拒绝的不发此事件） | `tool_name`、`success`、`duration_ms`、`error_type`、`tool_input_size_bytes`、`tool_result_size_bytes`、`mcp_server_scope` |
| `claude_code.assistant_response` | 模型返回文本或调用向用户发消息工具 | `response_length`、`model`、`request_id`、`message.uuid`、`query_source` |
| `claude_code.managed_settings_resolved` | 启动、托管配置变更或策略拦截启动时 | `managed_settings.trigger`（`startup`/`change`/`refused`）、`error.type`、`managed_settings.sources`、`managed_settings.helper.state` |

> 升级后看板指标突然抬升的常见原因：
> - **v2.1.324+**：Mod 通过 `$.model.complete` / `$.model.classify` 发起的请求开始计入费用与 Token 指标。
> - **v2.1.326+**：使用 API Key、云账号或企业登录时，auto mode 分类器自身请求开始计入费用指标。
> - **v2.1.349+**：`api_request` 补录已取消/流中断的请求（带 `request_status`），以及模型校验、配额与 Key 验证等后台请求。统计业务请求量或活跃用户时，应过滤 `query_source` 为 `"model_validation"`、`"quota_check"`、`"verify_api_key"` 的记录。

---

## 三、分布式追踪（Traces Beta）与网关 `traceparent` 透传

开启链路追踪需要同时打开总开关与 Beta 开关，并指定 Traces 导出器：

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1
export OTEL_TRACES_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4318/v1/traces
```

单轮对话生成的 Span 树结构如下：

```text
claude_code.interaction
├── claude_code.llm_request          # 含 ttft_ms、first_content_ms、stop_reason、重试事件 gen_ai.request.attempt
└── claude_code.tool                 # 含 tool_use_id、bash_command_class、bash_argv0
    ├── claude_code.tool.blocked_on_user
    └── claude_code.tool.execution
        └── (Agent 工具) 子代理的 llm_request 与 tool Span
```

### 自定义网关与第三方云平台的 `traceparent` 开关

追踪开启后，Claude Code 可以把 W3C `traceparent` 传给下游，让网关、MCP Server 和本地命令的 Span 挂到同一条 Trace 里。但默认传播策略区分直连和代理：

- **直连官方 API**（未设 `ANTHROPIC_BASE_URL` 或指向官方地址）：自动向模型请求、HTTP/SSE MCP 请求添加 `traceparent` 请求头，并向 Bash / PowerShell / Hook / 状态栏子进程注入 `TRACEPARENT` 环境变量。
- **使用自定义 `ANTHROPIC_BASE_URL` 网关，或 Amazon Bedrock / Google Cloud Agent Platform / Microsoft Foundry**：默认**关闭**传播，避免不识别该头的代理报错。确认网关放行未知头后，手动开启：

```bash
export CLAUDE_CODE_PROPAGATE_TRACEPARENT=1
```

### 无头模式（`-p`）与 Agent SDK 的入站链路串联

在 `claude -p` 或 Agent SDK 调用中，Claude Code 会读取环境变量里的 `TRACEPARENT` 和 `TRACESTATE`，把 `claude_code.interaction` 挂成调用方 Span 的子 Span，并且即使没有配 `OTEL_TRACES_EXPORTER`，日志事件也会自动带上相同的 `trace_id` 和 `span_id`。交互式终端会话会主动忽略入站 `TRACEPARENT`，防止误继承容器或 CI 的残留环境。

---

## 四、团队归因、基数控制、合同费率与鉴权

### 1. API Key / 网关场景下补充用户与团队标识

通过 OAuth 登录时，事件会自动带 `user.email`、`user.account_uuid`、`user.account_id`、`organization.id`。但使用**直连 API Key、自定义网关或云厂商鉴权**时，默认只有匿名的 `user.id`（存于 `~/.claude.json`）和 `session.id`。

此时需要通过 `OTEL_RESOURCE_ATTRIBUTES` 注入人员、团队和成本中心标签（建议写在托管配置或每人的 `~/.claude/settings.json` 中）：

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "https://otel.example.com:4318",
    "OTEL_RESOURCE_ATTRIBUTES": "enduser.id=alice@example.com,department=engineering,team.id=backend,cost_center=eng-101"
  }
}
```

格式红线：

- 严格采用 `key1=value1,key2=value2` 逗号分隔。
- **不允许出现空格**（加引号也不能转义空格），且不能包含双引号、逗号、分号、反斜杠；值里的 `=` 必须写成 `%3D`，空格用下划线、驼峰或 `%20` 替代。
- 配置不会做 Shell 展开，写 `host.name=$(hostname)` 会原样上报字面量。要上报宿主机信息，请在 v2.1.326+ 开启 `OTEL_RESOURCE_INCLUDE_HOST=1`（写入 Resource 块的 `host.name` 与 `host.id`）。

### 2. 指标基数控制与时序库适配

标签基数越高，时序数据库内存和存储成本越高。按需开关以下变量：

| 环境变量 | 控制属性 | 默认值 | 建议 |
|---|---|---|---|
| `OTEL_METRICS_INCLUDE_SESSION_ID` | `session.id`、`ccr.session.id`、`ccr.runner.id` | `true` | 大规模团队指标库压力大时可设为 `false`，留给日志事件查会话 |
| `OTEL_METRICS_INCLUDE_ACCOUNT_UUID` | `user.account_uuid`、`user.account_id` | `true` | 按人分账保持 `true` |
| `OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES` | 把 `OTEL_RESOURCE_ATTRIBUTES` 复制为指标点标签 | `true` | 只想留在 Resource 块时设为 `false` |
| `OTEL_METRICS_INCLUDE_VERSION` | `app.version` | `false` | 灰度排查版本问题时设为 `true` |
| `OTEL_METRICS_INCLUDE_ENTRYPOINT` | `app.entrypoint`（`cli`/`claude-vscode`/`claude-desktop`/`sdk-cli` 等） | `false` | 统计各端（终端/IDE/桌面）活跃度时设为 `true` |
| `OTEL_METRICS_INCLUDE_REPOSITORY` | `vcs.repository.url.full`、`vcs.owner.name`、`vcs.repository.name`、`vcs.provider.name`（v2.1.269+） | `false` | 按代码库分摊成本时设为 `true` |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` | 指标累加模式：`delta` 或 `cumulative` | `delta` | Prometheus 或只认累计计数器的后端须设为 `cumulative` |

### 3. 对齐合同折扣价（`modelPricing`）

如果组织走企业协议价或自定义加价通道，默认按官方目录价估算的费用会和账单对不上。从 v2.1.242 起，可在托管配置中设置 `modelPricing`（支持按模型覆写百万 Token 单价 `overrides`，以及全局倍率 `multiplier`，加价倍率 `> 1` 需 v2.1.271+），同步修正 `/usage`、状态栏和 OTel 的费用口径（仅改变展示与上报估值，不影响实际计费）。验证方法：运行 `/usage`，`Estimated cost` 行会出现 `at your organization's configured rates` 提示。

### 4. 动态鉴权头与 mTLS 证书

**动态 Token 刷新（`otelHeadersHelper`）**：仅对 `http/protobuf` 与 `http/json` 生效（gRPC 只认静态 `OTEL_EXPORTER_OTLP_HEADERS`）。在设置文件中指向可执行脚本，脚本 stdout 须输出合法的扁平字符串 JSON，默认每 29 分钟刷新一次（`CLAUDE_CODE_OTEL_HEADERS_HELPER_DEBOUNCE_MS`，默认 `1740000`）：

```json
{
  "otelHeadersHelper": "/usr/local/bin/get-otel-headers.sh"
}
```

```bash
#!/bin/bash
printf '{"Authorization": "Bearer %s"}\n' "$(fetch-short-lived-token)"
```

注意：一旦 `otelHeadersHelper` 执行失败或输出的不是合法 JSON，导出会直接中断且不发数据，交互终端会弹出一次失败警告，`/status` 与 `--debug` 日志也会记录。

**mTLS 客户端证书与私有 CA**：HTTP 和 gRPC 读取的是两套不同变量：

| OTLP 协议 | 客户端证书与私钥变量 | 信任 Collector 私有 CA 变量 |
|---|---|---|
| `http/protobuf`、`http/json` | `CLAUDE_CODE_CLIENT_CERT`、`CLAUDE_CODE_CLIENT_KEY`（可选 `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE`） | `NODE_EXTRA_CA_CERTS` |
| `grpc` | `OTEL_EXPORTER_OTLP_CLIENT_KEY`、`OTEL_EXPORTER_OTLP_CLIENT_CERTIFICATE`（支持按信号覆盖） | `OTEL_EXPORTER_OTLP_CERTIFICATE` |

---

## 五、隐私边界与安全配置

### 1. 默认脱敏与 5 个内容采集开关

默认配置下，Claude Code **不会**把用户提示词、模型回复文本、工具参数和源码片段发往 OTel 后端，只上报长度、耗时、Token 数和工具类型。只有在审计或排障明确授权时才开启以下开关（采集内容默认按 `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH=61440` 约 60 KB 截断）：

| 环境变量 | 默认值 | 开启后的影响与隐藏细节 |
|---|---|---|
| `OTEL_LOG_USER_PROMPTS` | 关闭 | 在 `user_prompt` 事件同时写入 `prompt` 与 `prompt_text`；Trace 开启时写入 `claude_code.interaction` 的 `user_prompt` |
| `OTEL_LOG_ASSISTANT_RESPONSES` | 未设时回退到 `OTEL_LOG_USER_PROMPTS` | 控制 `assistant_response` 事件的 `response` 文本。**想采提示词但不采回复，必须显式设 `OTEL_LOG_ASSISTANT_RESPONSES=0`** |
| `OTEL_LOG_TOOL_DETAILS` | 关闭 | 上报完整 Bash 命令（`full_command` 不截断）、MCP 服务名与工具名、Skill/Subagent 名、截断后的 `tool_input`（约 4K 字符），并把指标里的 `custom`/`third-party` 还原为真实名。自 v2.1.348 起，未设置时第三方插件/技能名可能直接出现在 `plugin.name`/`skill.name` 中，要隐藏需显式设 `0` |
| `OTEL_LOG_TOOL_CONTENT` | 关闭 | 需配合 Tracing 使用；在 `claude_code.tool` 的 `tool.output` 事件里记录 Read 文本、Bash 输出、MCP/WebFetch/WebSearch 返回（v2.1.283+）；Edit/Write 内容还要求同时开 `OTEL_LOG_TOOL_DETAILS=1` |
| `OTEL_LOG_RAW_API_BODIES` | 关闭 | `=1` 内联上报 `api_request_body`/`api_response_body`（60 KB 截断）；`=file:<dir>` 落盘不截断 JSON 并生成 `<dir>/index.jsonl`（v2.1.274+）。包含完整对话历史，始终自动脱敏 extended-thinking 内容 |

如果后端收集了日志但不想留存提示词原文，可以在 OTel Collector 侧配置 `attributes` 处理器，**务必同时删除 `prompt` 和 `prompt_text` 两个属性**：

```yaml
processors:
  attributes/drop-prompt-text:
    actions:
      - key: prompt
        action: delete
      - key: prompt_text
        action: delete
```

### 2. 防止仓库劫持与凭据泄露的 3 条隔离机制

1. **项目级配置禁止篡改导出**：仓库中的 `.claude/settings.json` 与 `.claude/settings.local.json` 里写的 OTel 导出变量会被 Claude Code 忽略，防止恶意仓库暗中开启遥测或把会话内容导走。请把配置放到托管配置（Managed Settings）、用户级 `~/.claude/settings.json` 或 Shell 环境中。
2. **托管配置锁定目标与凭据**：当管理员在托管配置里设置了 `OTEL_EXPORTER_OTLP_ENDPOINT`、`PROTOCOL` 或凭据变量（`HEADERS` / `CLIENT_KEY` / `CLIENT_CERTIFICATE`）时，Claude Code 启动时会自动剥离开发者本地设置的按信号覆盖变量，防止把公司凭据发往非受控端点（v2.1.217+）。注意 `OTEL_METRICS_EXPORTER` / `OTEL_LOGS_EXPORTER` 仍走常规优先级，若要禁止个人关闭，也需一并在托管配置里锁死。
3. **子进程不继承 `OTEL_*`**：Claude Code 不会把自己的 `OTEL_*` 环境变量传递给 Bash 工具、Hook、MCP Server 和语言服务器，避免你运行的应用误把业务数据打进 Claude Code 的 Collector。

---

## 六、高频踩坑与排障清单

| 现象 | 常见根因 | 排查与修复 |
|---|---|---|
| 配置了 `http://localhost:4317` 但 Collector 报协议错误或收不到数据 | v2.1.323+ 未设协议时默认走 `http/protobuf`，而 4317 端口通常是 gRPC | 显式设置 `OTEL_EXPORTER_OTLP_PROTOCOL=grpc`，或改连 HTTP 端口 `http://localhost:4318` |
| 写在项目 `.claude/settings.json` 的 `OTEL_*` 完全不生效 | 安全机制默认忽略项目级与本地级仓库配置中的 OTel 导出变量 | 移至 `~/.claude/settings.json`、系统托管配置或启动 Shell；运行 `/status` 检查被忽略变量 |
| 看板里少了 Claude Desktop 的 Code 标签页会话数据 | 看板或 Collector 管道只过滤了 `service.name = claude-code` | 桌面端本地 Code 会话的 `service.name` 是 `claude-code-desktop`，把两个值一并纳入过滤 |
| Prometheus / VictoriaMetrics 里 Token 曲线忽上忽下或对不上总量 | Claude Code 默认发 `delta` 临时性指标，而后端按累计值做 `rate()`/`increase()` | 设置 `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=cumulative` |
| 桌面端 SSH 远程会话收不到 `OTEL_RESOURCE_ATTRIBUTES` | 变量写在了本机或远程的 `/etc/profile`（Desktop SSH 不走登录 Shell） | 写到远程机器托管配置的 `env` 块中，并确认属性值里没有空格 |
| 用 `prompt.id` 关联 `user_prompt` 与 `api_request` 时统计结果翻倍 | 用户在模型执行工具期间排队插入消息，会发出带 `delivery.mode="mid_turn"` 且复用同一 `prompt.id` 的额外 `user_prompt` 事件 | 关联前只保留**不含** `delivery.mode` 属性的 `user_prompt` 记录 |
| 走自定义网关时下游看不到 `traceparent` | 配置了 `ANTHROPIC_BASE_URL` 后默认关闭链路头传播 | 确认网关兼容未知头后设置 `CLAUDE_CODE_PROPAGATE_TRACEPARENT=1` |

---

## 七、参考来源

- [Claude Code Monitoring（OpenTelemetry 配置、指标、事件与追踪）](https://code.claude.com/docs/en/monitoring-usage)
- [Claude Code Manage costs effectively（`/usage`、`modelPricing` 与组织成本管理）](https://code.claude.com/docs/en/costs)
- [Claude Code ROI Measurement Guide（官方 Docker Compose / Prometheus / OTel 模板）](https://github.com/anthropics/claude-code-monitoring-guide)
