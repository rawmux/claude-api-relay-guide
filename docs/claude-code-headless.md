# Claude Code 无头模式与自动化脚本实战指南：`claude -p`、`--bare`、结构化输出与 CI 排障

在 CI/CD 流水线、Git Hook 或本地批处理脚本中调用 Claude Code，不需要启动交互式终端界面，只需加上 `-p`（`--print`）参数即可进入**无头（非交互）模式**。运行成功时进程返回退出码 `0`，失败返回非零退出码，方便 Shell 或 Python 脚本直接按状态分支。

不过，把交互式命令直接搬进无人值守脚本很容易踩坑：未加隔离参数时会自动加载项目目录里未受信任的 Hooks 和 MCP Server；遇到需要人工确认的工具调用会卡住或直接拒绝；管道输入超过上限会中断；重定向 `stderr` 后还会吞掉无效 MCP 配置的启动警告。

本文依据 Claude Code 官方文档编写（参数、版本号与环境变量核对于 **2026 年 12 月**），梳理 `claude -p` 的核心模式、JSON 与流式输出解析、无人值守权限与预算上限、多用户提示词缓存优化、后台等待与进程信号处理，以及高频踩坑排查。

---

## 一、基础用法与 `--bare` 极简模式

### 1. 标准调用与管道输入上限

最基础的非交互调用只需传入 `-p` 和提示词，或通过 `stdin` 管道喂入日志与 `git diff`：

```bash
# 直接问答
claude -p "What does the auth module do?"

# 管道传入构建日志并输出到文件
cat build-error.txt | claude -p "concisely explain the root cause of this build error" > output.txt
```

在 `package.json` 或 Makefile 中把 `git diff` 管道传给 Claude，可以避免额外授予 Bash 权限：

```json
{
  "scripts": {
    "lint:claude": "git diff main | claude -p \"you are a typo linter. for each typo in this diff, report filename:line on one line and the issue on the next. return nothing else.\""
  }
}
```

使用管道输入时的两个边界：

- **10 MB 上限**：通过 `stdin` 管道传入的数据上限为 **10 MB**。超出后 Claude Code 会输出明确报错并以非零状态退出。处理大文件时应先落盘，再在提示词里写文件路径让 Claude 读取。
- **参数冲突**：`-p` 不能与 `--bg` 同时使用；也不能与带任务描述的 `--cloud` 联用（仅有会话 ID 时，`--cloud <session_id> -p` 会向该云端会话追加一条消息并退出）。

### 2. 安全与性能分水岭：`--bare` 模式

默认情况下，即使不进入交互界面，`claude -p` 也会像交互会话一样扫描并加载工作目录与 `~/.claude` 下的 Hooks、Skills、自定义命令、Subagents、MCP Server、Auto Memory 和 `CLAUDE.md`。

> [!WARNING]
> 在未受信任的仓库目录直接执行 `claude -p`（不加 `--bare`）时，**不会弹出工作区信任确认框，也不会弹出 MCP Server 授权确认**，项目 `.claude/settings.json` 中的 Hooks 和 `.mcp.json` 中的 MCP Server 会直接运行。

对于自动化脚本和 CI 环境，官方建议加上 `--bare`（等价于设置环境变量 `CLAUDE_CODE_SIMPLE=1`），并在未来版本中 `--bare` 将成为 `-p` 的默认行为。开启 `--bare` 后：

1. **跳过自动发现**：不自动加载 Hooks、Skills、自定义命令、Subagents、MCP Server、Auto Memory 与 `CLAUDE.md`。例外是通过 `--add-dir` 显式传入的目录，仍会加载其中的 `.claude/skills/`（但跳过 `.claude/commands/` 和 `.claude/agents/`）。
2. **认证方式切换**：**不会读取 OAuth 登录态或系统钥匙串**。使用 Anthropic API 或自定义兼容网关时，必须通过环境变量提供 `ANTHROPIC_API_KEY`，或在 `--settings` JSON 中配置 `apiKeyHelper`（Amazon Bedrock、Google Cloud Agent Platform 和 Microsoft Foundry 仍按各自云凭据机制读取）。
3. **精简运行时（v2.1.286+）**：默认仅保留 Bash、文件读取和文件编辑工具；不注入系统提醒（system reminders），也不会把超时命令或子代理转入后台执行。
4. **Hooks 仍不执行**：在 `--bare` 模式下，即使通过 `--settings` 或 `--plugin-dir` 传入 Hooks，也不会触发运行。如果流程强依赖 Hook，不要启用 `--bare`。

在 `--bare` 模式下按需显式注入上下文的常用参数：

```bash
export ANTHROPIC_API_KEY="你的API_KEY"
claude --bare -p "Summarize README.md" --allowedTools "Read"
```

| 需要加载的内容 | 对应 CLI 参数 |
|---|---|
| 追加系统提示词 | `--append-system-prompt` / `--append-system-prompt-file` |
| 配置文件 | `--settings <file-or-json>`（文件不超过 2 MiB） |
| MCP Server | `--mcp-config <file-or-json>` |
| 自定义子代理 | `--agents <file-or-json>`（`-p` 下支持传 JSON 文件路径，v2.1.281+） |
| 插件 | `--plugin-dir <path>` / `--plugin-url <url>` |

### 3. `--bare`、`--safe-mode` 与 `--restricted` 对比

| 参数 | 适用场景 | 凭据读取 | 工具与配置范围 |
|---|---|---|---|
| `--bare` | CI 与脚本自动化（追求快启动、隔离仓库配置） | 仅读 `ANTHROPIC_API_KEY` / `apiKeyHelper` / 云平台凭据，不读 OAuth 与钥匙串 | 仅保留 Bash、读写编辑；跳过自动发现，可用 `--mcp-config` 等按需挂载 |
| `--safe-mode` | 排查本地配置故障（如验证是否触发自动模型回退） | 正常读取认证与模型配置 | 禁用个人自定义配置，保留内置工具、权限与部分托管配置 |
| `--restricted`（v2.1.248+） | 评测沙盒（eval harness） | 正常加载托管配置与 `--settings` | 移除 `WebFetch` 及内置命令/代码执行工具，文件工具限制在工作目录内，禁止 `bypassPermissions` 与新建云会话 |

---

## 二、结构化输出与流式事件解析

通过 `--output-format` 控制输出形态，共三种可选值：

- `text`（默认）：纯文本响应。
- `json`：单次完整 JSON 对象，包含 `.result`、`.session_id`、`total_cost_usd` 及分模型费用明细。
- `stream-json`：换行分隔的 JSON 事件流（NDJSON），配合 `--verbose` 使用；加上 `--include-partial-messages` 可逐增量块接收文本。

### 1. 用 `--json-schema` 强制按 Schema 提取字段

需要将结果交给下游程序消费时，结合 `--output-format json` 与 `--json-schema`，校验后的结构化数据会落在返回 JSON 的 `.structured_output` 字段中：

```bash
claude -p "Extract the main function names from auth.py" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}' \
  | jq '.structured_output'
```

使用 `--json-schema` 的两个注意事项：

- **Schema 预检与 `format` 行为**：传入非法 JSON Schema 时，CLI 会直接报错 `Error: --json-schema is not a valid JSON Schema` 并退出；Schema 中的 `"format"` 关键字（如 `"format": "email"`）仅作提示注解，客户端不做强校验。
- **判空保护**：如果模型拒绝请求或未生成合规结果，返回 JSON 中**不会包含 `structured_output` 字段**。下游脚本取字段前必须先判断是否存在。

提取纯文本结果或读取费用估值（注：`total_cost_usd` 为客户端估算值，可能与实际账单存在差异）：

```bash
claude -p "Summarize this project" --output-format json | jq -r '{session_id, total_cost_usd, result}'
```

### 2. 流式输出（`stream-json`）与关键事件字段

实时输出增量文本时，可用 `jq -rj` 提取 `text_delta`：

```bash
claude -p "Explain recursion" \
  --output-format stream-json \
  --verbose \
  --include-partial-messages | \
  jq -rj 'select(.type == "stream_event" and .event.delta.type? == "text_delta") | .event.delta.text'
```

如果程序消费输出流较慢，Claude Code 退出前最多等待 **30 秒**让缓冲输出排空。此外，自动化脚本还应重点监听三类系统事件：

#### (1) `system/init`：CI 启动门禁（插件与 MCP 加载校验）

传入 `--mcp-config` 且联用 `-p` 时，Claude Code 会在第一轮对话前等待连接挂起的 MCP Server，最长等待 `MCP_TIMEOUT`（默认 **30 秒**，v2.1.221+）。若某条 MCP 配置校验失败（例如写了 `url` 却漏了 `type`），**Claude Code 会跳过该 Server 并继续运行直到正常退出**。

更隐蔽的是：**在终端直接跑会向 `stderr` 打印警告，但一旦重定向 `stderr` 或在 CI Runner 中捕获，终端警告不会输出，错误只出现在 `system/init` 事件的 JSON 字段中**。因此 CI 门禁应直接校验以下字段是否非空：

| 事件字段 | 说明 | 关键细节 |
|---|---|---|
| `plugins` / `plugin_errors` | 插件加载结果 | 存在错误时才出现 `plugin_errors`（含 `plugin`、`type`、`message`；v2.1.283+ 含解析后的绝对路径 `path`） |
| `mcp_servers` / `mcp_server_errors` | MCP 加载结果 | `mcp_server_errors` 的 `type` 包括 `unknown_type`、`url_missing_type`、`invalid_config`、`reserved_name` 等；无错误时省略该键 |
| `capabilities` | 协议能力声明 | 数组形式（如 `interrupt_receipt_v1`），建议按能力特性判断而非比对版本号字符串 |

#### (2) `system/api_retry`：监控 API 重试与错误类型

当调用自定义网关或官方接口遭遇可重试异常时，流中会发出 `type: "system"`, `subtype: "api_retry"` 事件，包含：

- `attempt` / `max_retries` / `retry_delay_ms`：当前重试次数、允许上限与退避毫秒数。
- `error_status`：失败 HTTP 状态码；若未收到任何响应头则为 `null`，并在 v2.1.261+ 附带 `no_response`（含 `waited_ms` 与 `retry_wait_ms`）。
- `error`：错误分类，包括 `authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`rate_limit`、`overloaded`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error`、`unknown`。

注：在 v2.1.246+ 中，若 `apiKeyHelper` 返回的凭据遇到 `401` 或 `403`，前两次重试会静默触发（仍计入 `attempt`），从连续第 3 次重试起才发出 `system/api_retry` 事件。

#### (3) 子代理流式消息追踪

流中来自子代理或 `context: fork` Skill 的消息会带有非空的 `parent_tool_use_id`（主对话消息该字段为 `null`）。默认只输出子代理的 `tool_use` 与 `tool_result` 块；如需重建完整文本与思考过程，需传 `--forward-subagent-text`（或设 `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT=1`，要求 v2.1.211+）。

---

## 三、无人值守权限、预算封顶与提示词缓存

### 1. 权限基准与免卡死配置

从 Claude Code **v2.1.302** 起，未显式指定权限模式时，`claude -p` 默认以 **Manual（`default`/`manual`）模式**启动：任何需要确认的工具调用都会被拒绝（除非 Hook 或 `--permission-prompt-tool` 放行）。脚本常用三种放行方式：

- **按工具白名单放行（`--allowedTools`）**：支持权限规则语法。注意命令前缀通配符前**必须带空格**，例如 `Bash(git diff *)` 只匹配 `git diff` 及其参数，若写成 `Bash(git diff*)` 会连带匹配 `git diff-index`。另外，在 `auto` 模式下，裸写的 `Bash` 宽泛放行规则会被自动丢弃，改由分类器逐条评估。
- **按权限模式整体设定（`--permission-mode`）**：
  - `dontAsk`：直接拒绝所有原本需要弹窗确认的调用，仅放行工作目录只读与显式 `allow` 规则，适合只读扫描或严格受控的 CI 任务。
  - `acceptEdits`：自动放行文件编辑及 `mkdir`、`touch`、`mv`、`cp` 等常见文件系统命令，其余 Shell 与网络命令仍受规则约束。
  - `auto`：由分类器自动评估大部分操作安全性。
- **彻底关闭无人值守等待（`--permission-prompts none`，v2.1.259+）**：当配置了 `--permission-prompt-tool` 或 Agent SDK 回调，但运行环境中无人响应时，传入 `--permission-prompts none`（或持久化配置 `permissions.denyInsteadOfPrompting: true`）会直接拒绝所有落入弹窗的请求，并自动移除 `AskUserQuestion` 等人工交互工具，防止流水线无限挂起。被拒记录会以 `permission_denied` 消息和最终结果里的 `permission_denials` 数组返回。

示例：只允许检查暂存区并提交 Git Commit 的安全脚本：

```bash
claude -p "Look at my staged changes and create an appropriate commit" \
  --allowedTools "Bash(git diff *),Bash(git log *),Bash(git status *),Bash(git commit *)"
```

### 2. 轮次、预算与过载回退控制

| 参数 | 作用 | 注意事项 |
|---|---|---|
| `--max-turns <n>` | 限制最大 Agent 回合数 | 默认不设限；配合 `--input-format stream-json` 时，被截断时排队的消息会在新一轮重新按上限计数 |
| `--max-budget-usd <amount>` | 估算费用达到上限时中止 | 基于客户端估算（v2.1.217+ 会强制停止运行中的子代理并报 `Budget limit reached`）。单次请求可能略微超出预算，需留余量；通过 `--continue`/`--resume` 恢复时，**此前会话已花费的金额不计入本次预算上限** |
| `--fallback-model <list>` | 主模型过载或不可用时自动切换 | 支持逗号分隔列表，如 `--fallback-model sonnet,haiku` |
| `--tools` / `--disallowedTools` | 裁剪可用工具集 | `--tools ""` 禁用所有内置工具；`--disallowedTools "mcp__*"` 禁用全部 MCP 工具 |

### 3. 多用户 / CI 场景下的提示词缓存优化

在自定义网关或官方 API 按量计费时，自动化脚本每轮带入的默认系统提示词非常可观，可以通过以下参数提高前缀缓存（Prompt Caching）命中率：

1. **`--exclude-dynamic-system-prompt-sections`**：把每台机器/每个用户各自不同的动态上下文（如本地 Auto Memory 路径）从 System Prompt 移到第一条 User Message 中。配合 `-p` 执行批处理或多人共用同一 CI 模板时，可以让不同机器发出的请求共享同一段 System Prompt 缓存前缀。
2. **`__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__`（v2.1.275+）**：使用 `--system-prompt` 或 `--system-prompt-file` 自定义整段系统提示词时，如果前半段固定、后半段每次运行动态变化，可以在两者之间单独放一行 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__`，Claude Code 会自动在边界上方插入缓存断点（Cache Breakpoint）。
3. **`--system-prompt-snapshot off`（v2.1.257+）**：正常会话会在首轮请求锁定系统提示词快照直到压缩，以保住缓存前缀。如果你正在用 `--continue` 反复调试 `--append-system-prompt` 的措辞，记得加上 `--system-prompt-snapshot off`，否则后续续接轮次不会读取你新改的提示词文本。

---

## 四、会话续接、后台等待与信号处理

### 1. 续接或隔离单次执行记录

```bash
# 捕获会话 ID，在后续步骤精准续接（支持跨目录按 ID 查找）
session_id=$(claude -p "Start a review" --output-format json | jq -r '.session_id')
claude -p "Continue that review" --resume "$session_id"

# 分叉会话，保留原记录同时另开分支测试
claude -p "Try an alternative approach" --resume "$session_id" --fork-session

# 一次性任务不写入本地会话历史
claude --bare -p --no-session-persistence "Lint this diff"
```

注：普通交互式 `claude -c` 会跳过 `-p`、Agent SDK 和 `/loop` 产生的会话；而 `claude -p --continue` 则会包含这三类会话，并在 v2.1.257+ 中支持续接已结束的后台会话。`--resume` 除了传会话 ID 或名称，也可以直接传 `.jsonl` 转录文件的绝对路径。

### 2. 退出前后台任务等待规则

当 `claude -p` 主轮次结束且 `stdin` 关闭后，如果模型在执行过程中启动了后台工作，进程不会立刻退出，而是遵循以下等待规则：

- **10 分钟空闲等待上限**：默认通过 `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` 控制（默认 `600000` 毫秒，即 10 分钟，v2.1.182+；设为 `0` 表示无限等待）。超过上限后，未完成的后台子代理、工作流或 Monitor 监控会被中止并丢弃部分结果。
- **例外情况**：由主对话直接启动的后台命令（如 watch 构建或本地服务）不受 10 分钟空闲上限截断，直到命令退出或达到自身超时；通过文本提示触发的 `/loop` 定时唤醒同样不受 10 分钟上限截断。
- **两类提前退出坑**：
  1. 若上层脚本使用 `--input-format stream-json` 并过早关闭了 `stdout` 读取端，后台命令与 Monitor 会收到 `Nothing reads the output any more` 并提前中止。
  2. 若**子代理**中的 Bash 命令触发默认超时（`BASH_DEFAULT_TIMEOUT_MS`，默认 `120000` 毫秒即 2 分钟）被转入后台，主 `claude -p` 进程可能直接以状态码 `0` 退出而不等待它完成。跑长耗时构建或测试时，建议调高环境变量，例如 `BASH_DEFAULT_TIMEOUT_MS=300000`（5 分钟，最大可配合 `BASH_MAX_TIMEOUT_MS` 调高）。
  3. 远程 **MCP 后台任务**及自动转后台的 MCP 长期调用，`-p` 模式不会等待其完成，需要后续通过 `--resume` 回到原会话查看结果。

### 3. 进程停止：`SIGTERM` 与 `SIGINT` 的区别

- 发送 **`SIGTERM`**（如 `kill` 或进程管理器超时强杀）：Claude Code 会以退出码 **143** 退出，立刻终止仍在运行的 Bash 进程树，仅执行 `SessionEnd` Hook，**不会发新请求且当前轮次不保存最终结果**。
- 发送 **`SIGINT`**（或在 Agent SDK 中调用 `interrupt()`）：先正常收尾当前轮次，再退出进程。
- 若被中断的会话需要后续接着跑完刚才那一轮，可在恢复时设置环境变量 `CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1`（默认 continuation 提示词为 `Continue from where you left off.`）。

---

## 五、高频踩坑与排障速查

### 1. 加了 `--bare` 后报认证失败 / 提示未登录

- **原因**：`--bare`（或 `CLAUDE_CODE_SIMPLE=1`）出于隔离与启动速度考虑，**刻意不读取系统钥匙串和 OAuth 登录信息**。
- **解决**：运行前显式导出 `ANTHROPIC_API_KEY`（连自定义网关时同步设好 `ANTHROPIC_BASE_URL`），或在 `--settings` 传入的 JSON 中配置 `apiKeyHelper`。可以用 `claude auth status` 检查当前解析出的 `authMethod` 与 `configDirectory`。

### 2. CI 脚本里 MCP 配置写错却没报错，工具直接缺失

- **原因**：`claude -p` 遇到无效的 `--mcp-config` 条目会跳过并继续执行；当 `stderr` 被 CI 重定向或采集时，终端警告被抑制。
- **解决**：改用 `--output-format stream-json --verbose`，在流水线脚本里解析首条 `system/init` 事件，只要存在 `mcp_server_errors` 或 `plugin_errors` 字段就直接让 CI 失败。

### 3. `--allowedTools` 规则意外匹配或突然失效

- **原因**：常见有两种情况，一是 `Bash(git diff*)` 漏掉星号前的空格导致匹配范围扩大；二是在 `--permission-mode auto` 下写了裸的 `Bash`，被分类器安全机制自动忽略。
- **解决**：前缀匹配务必写成 `Bash(git diff *)`；在 `auto` 模式下不要依赖裸 `Bash` 放行，改由分类器评估或切回 `dontAsk` / `acceptEdits` 配合细粒度规则。

### 4. `--json-schema` 拿不到 `.structured_output`

- **原因**：任务被拒、超轮次/预算中止时，响应 JSON 会省略 `structured_output` 键；此外 `"format"` 字段仅作提示不保证格式强一致。
- **解决**：脚本用 `jq -e '.structured_output'` 校验存在性与非空，并配合 `--max-turns` 留足生成余量。

### 5. `claude -p` 跑 `--max-budget-usd` 还是花超了

- **原因**：该上限基于客户端侧估算，单轮长输出或并行子代理可能在触发阈值时略微溢出；且 `--continue`/`--resume` 恢复会话时，历史轮次的累计花费不计入本次新设置的上限。
- **解决**：设置低于实际容忍值的预算留出缓冲，并在结果 JSON 中读取 `total_cost_usd` 与服务端账单核对。

### 6. 排障常用诊断命令

```bash
# 1. 检查当前认证方式、配置目录与凭据过期时间（JSON 输出，已登录返回 0，未登录返回 1）
claude auth status

# 2. 不启动会话，只读检查安装健康度与配置文件语法错误
claude doctor

# 3. 抓取网关重试与启动加载事件，排查 401/403/429/timeout
claude --bare -p "ping" \
  --output-format stream-json \
  --verbose \
  --debug-file /tmp/claude-headless-debug.log
```

---

## 六、参考资料

- [Run Claude Code programmatically (`claude -p`)](https://code.claude.com/docs/en/headless)
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Claude Code Environment variables](https://code.claude.com/docs/en/env-vars)
- [Choose a permission mode](https://code.claude.com/docs/en/permission-modes)
