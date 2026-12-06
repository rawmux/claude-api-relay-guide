# Claude Code 接入 MCP 实战指南：传输协议、作用域优先级、Tool Search 与常见配置坑

在日常开发中把工单详情、监控报错或数据库表结构手动复制进对话，既低效又容易漏掉上下文。Claude Code 通过 **MCP（Model Context Protocol）** 直接连接本地进程或远程服务，让 Claude 自主读取外部数据并调用工具。但在接入多个 MCP 服务后，常见痛点很快会出现：工具定义占用过多上下文、环境变量在远程配置里被静默置空、项目 `.mcp.json` 始终停在待审批状态，或者经由自定义网关（`ANTHROPIC_BASE_URL`）请求时触发 `defer_loading` 参数报错。

本文依据 Claude Code 官方 MCP 文档编写（内容、版本号与参数核对于 **2026 年 12 月**），整理 4 种传输协议的接入与配置转换、3 层作用域与凭据安全机制、Tool Search 按需加载与网关兼容策略、超时与输出限制，以及高频配置坑的排查方法。

---

## 一、4 种传输协议接入与通用配置转换

### 1. 传输协议对比与 `claude mcp add` 命令

Claude Code 支持 4 种客户端传输方式（另有仅限 Agent SDK 或桌面端宿主进程注册的 `"type": "sdk"` 内置传输）：

| 传输类型 | JSON `type` 值 | CLI 支持情况 | 典型场景 | 关键注意事项 |
|---|---|---|---|---|
| **HTTP（推荐）** | `"http"`（兼容 `"streamable-http"`） | `claude mcp add --transport http` | 远程云端 MCP 服务、需要 OAuth 2.0 认证的接口 | **v2.1.265+** 若服务仅支持 SSE 会自动回退；JSON 中写了 `url` 但漏写 `type` 会被当作 stdio 跳过 |
| **SSE（已弃用）** | `"sse"` | `claude mcp add --transport sse` | 仅暴露旧版 SSE 端点的服务 | 优先使用 `--transport http`；仅旧版本或需强制直连时指定 `sse` |
| **Stdio** | `"stdio"` | `claude mcp add --transport stdio` | 本地脚本、数据库客户端、需访问本机文件系统的工具 | 必须用 `--` 分隔 Claude 参数与启动命令；`--env` 后至少间隔一个选项再写服务名 |
| **WebSocket** | `"ws"` | 仅支持 `claude mcp add-json` 或 `.mcp.json` | 需要服务端主动推送事件的双向长连接 | `--transport` 参数**不接受** `ws`；仅支持请求头鉴权（`headers` / `headersHelper`），不支持 OAuth |

常用接入命令模板（默认写入 `local` 作用域，可加 `-s project` 或 `-s user`）：

```bash
# 1. 添加远程 HTTP 服务（推荐）
claude mcp add --transport http notion https://mcp.notion.com/mcp

# 2. 添加带认证请求头的远程 HTTP 服务（-t 与 -H 为短参数）
claude mcp add -t http secure-api https://api.example.com/mcp \
  -H "Authorization: Bearer YOUR_TOKEN"

# 3. 添加本地 stdio 服务（注意 --env 与服务名之间隔开一个选项，且命令放在 -- 之后）
claude mcp add --env DB_DSN=postgresql://readonly:pass@localhost:5432/app \
  --transport stdio db -- npx -y @bytebase/dbhub

# 4. 通过 JSON 字符串添加（支持 WebSocket 与 OAuth 配置）
claude mcp add-json events-server \
  '{"type":"ws","url":"wss://mcp.example.com/socket","headers":{"Authorization":"Bearer YOUR_TOKEN"}}'

# 5. 从标准输入管道传入 JSON（需 v2.1.327+，在会话外执行）
cat server.json | claude mcp add-json my-server -
```

### 2. 把其他客户端的 `mcpServers` 配置转为 Claude Code 命令

许多开源 MCP 文档只提供给 Claude Desktop 或其他客户端的 `mcpServers` JSON 块。用 `claude mcp add-json` 接入时，只需传入 `mcpServers` 内部的对象（不要带外层 `mcpServers` 包装键），并提前修复两点：

1. **有 `url` 没写 `type`**：必须补上 `"type": "http"`（或 `"sse"` / `"ws"`）。否则 Claude Code 会把缺少 `type` 的条目一律按 stdio 解析并报错跳过：`MCP server "<name>" has a "url" but no "type"`。
2. **名称含非法字符**：服务名只能包含字母、数字、连字符 `-` 和下划线 `_`。

如果本机已经在 Claude Desktop 配置好了服务（仅支持 macOS 与 WSL），可以直接交互式导入：

```bash
# 从 Claude Desktop 导入（会自动跳过名字含空格等非法字符的条目，重名时追加 _1 后缀）
claude mcp add-from-claude-desktop --scope user
```

### 3. 日常管理命令与将 Claude Code 作为 MCP 服务端

```bash
claude mcp list                  # 查看所有已配置服务及健康状态
claude mcp get <name>            # 查看单个服务的配置详情与 Issue 报错信息
claude mcp remove <name>         # 移除配置（同时清理本地存储的 OAuth Token）
claude mcp login <name>          # 在终端直接走 OAuth 登录（SSH 无浏览器环境加 --no-browser）
claude mcp logout <name>         # 吊销并清除已存的 OAuth 凭据
```

在交互会话内输入 `/mcp` 可查看工具数量、切换项目级启停或重连；**v2.1.284+** 支持执行 `/mcp reconnect all` 一次性重连所有失败或待认证的服务。

**v2.1.221+** 对之前连接过的 HTTP/SSE 服务启用了工具列表发现缓存（`/mcp` 中显示 `cached ... connects on first use`），启动时不立即建连，等到首次调用工具时再连接。该特性按账号灰度开启，可通过环境变量 `MCP_DISCOVERY_CACHE=1` 强制开启或 `0` 关闭。

如需把 Claude Code 自身暴露给其他 MCP 客户端（如 Claude Desktop）调用：

```bash
claude mcp serve
```

注意在客户端配置文件里写 `command` 时，若 `claude` 不在系统默认 `PATH` 中，需通过 `which claude` 查出绝对路径填入，避免出现 `spawn claude ENOENT`。对于本地 stdio 服务，Claude Code 退出时会发送停止信号：macOS/Linux 先发 `SIGINT`，100ms 后仍在运行发 `SIGTERM`，再过 400ms 发 `SIGKILL`；Windows（**v2.1.296+**）会先关闭 stdin，300ms 后结束进程树。

---

## 二、3 层作用域、优先级与环境变量安全机制

### 1. 作用域与合并优先级

| 作用域 | 生效范围 | 团队共享 | 实际存储位置 | 适用场景 |
|---|---|---|---|---|
| **`local`（默认）** | 仅当前项目 | 否 | `~/.claude.json` 中对应项目路径下 | 个人调试服务、含私密凭据的本地配置 |
| **`project`** | 当前项目 | 是（提交 Git） | 项目根目录 `.mcp.json` | 团队统一的仓库工具、文档或接口服务 |
| **`user`** | 本机所有项目 | 否 | `~/.claude.json` 全局区域 | 跨项目复用的个人常用工具 |

注意区分：**MCP 的 `local` 作用域存在 `~/.claude.json` 里**，而通用本地配置存在项目的 `.claude/settings.local.json` 里，两者位置不同。

当多个来源配置了同名（或同端点）服务时，Claude Code 按以下顺序由高到低取最先命中者，**整条配置直接生效，字段不会跨层合并**：

1. 组织托管配置 `managedMcpServers`（**v2.1.259+**）
2. `local` 作用域
3. `project` 作用域（`.mcp.json`）
4. `user` 作用域
5. 插件内置的 MCP 服务
6. `claude.ai` connectors（在 `claude -p`、Agent SDK 与 VS Code 会话中，connectors 排在插件服务之前）

`local` / `project` / `user` 之间按服务名去重；插件与 connectors 则按端点地址去重（忽略协议与域名大小写、HTTPS 默认 `:443` 端口及末尾斜杠差异）。

### 2. 项目 `.mcp.json` 审批与工作区信任边界

出于安全限制，首次进入包含 `.mcp.json` 的仓库时，Claude Code 会在交互界面弹窗要求逐项审批，可用 `claude mcp reset-project-choices` 重置历史审批选择。

在尚未受信任的目录中，提交到仓库 `.claude/settings.json` 里的 `enableAllProjectMcpServers` 和 `enabledMcpjsonServers` **会被直接忽略**，服务保持 `⏸ Pending approval` 状态。自 **v2.1.207** 起，未跟踪的 `.claude/settings.local.json` 中的审批规则同样需要目录先通过信任确认（除 `CLAUDE_CONFIG_DIR` 或用户主目录外）。只有在用户级 `~/.claude/settings.json`、托管配置或 `--settings` 传入的审批规则才会在未信任目录中生效。

### 3. `.mcp.json` 环境变量展开与凭据置空机制

`.mcp.json` 的 `command`、`args`、`env`、`url` 和 `headers` 支持 `${VAR}` 与 `${VAR:-default}` 语法：

```json
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

这里有三个极易踩中的细节：

1. **空字符串视作「已设置」**：如果环境变量被设成了 `export API_BASE_URL=""`，`${API_BASE_URL:-https://api.example.com}` 会展开为空字符串，导致 `url` 变成 `/mcp` 并报 `'url' is not a valid URL`。需要使用默认值时必须 `unset API_BASE_URL`。
2. **远程配置中的凭据变量会被读成空串**：为防止项目 `.mcp.json` 或第三方插件把你的模型或云厂商密钥外发给远端 MCP 服务，Claude Code 在解析远程服务的 `url` 和 `headers` 时，会把一系列敏感凭据变量强制读为空字符串（即使设置了 `:-default` 也会忽略）：
   - Claude Code 自身凭据：`ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN` 等
   - 云厂商凭据：`AWS_BEARER_TOKEN_BEDROCK` 等
   - 其他环境凭据：`HTTPS_PROXY`、`NPM_TOKEN` 等
   - 例外：`ANTHROPIC_BASE_URL` 仍会正常展开（前提是 URL 本身未内嵌用户名密码）。如果确实需要向自己的远程 MCP 传密钥，请换用自定义变量名（如 `MY_MCP_API_KEY`）。
3. **`CLAUDE_PROJECT_DIR` 的作用域差异**：该变量默认只注入到派生出的 stdio 服务进程环境中，并未设在 Claude Code 自身进程环境里；因此在 `.mcp.json` 或 `~/.claude.json` 的 `command`/`args` 中引用时，需写成 `${CLAUDE_PROJECT_DIR:-.}`（插件内置的 MCP 配置可直接用 `${CLAUDE_PROJECT_DIR}`）。

---

## 三、Tool Search 按需加载、网关兼容与插件工具命名

### 1. Tool Search 机制与 `ENABLE_TOOL_SEARCH`

连接大量 MCP 服务时，全部工具 Schema 会直接挤占上下文窗口。Claude Code 默认开启 **Tool Search**：会话启动时只注入工具名和 `server instructions`，完整工具定义延迟到 Claude 需要时通过 `ToolSearch` 工具按需检索加载。

支持条件：Anthropic API 上的 Claude Opus 4 / Sonnet 4 / Haiku 4.5 及更新模型（Google Cloud Agent Platform 需 Opus 4.5 / Sonnet 4.5 / Haiku 4.5 及更新模型；Azure 托管的 Microsoft Foundry 部署因服务端拒绝该特性会自动回退为全量预加载）。

通过环境变量 `ENABLE_TOOL_SEARCH` 控制模式：

| 变量值 | 行为说明 |
|---|---|
| 未设置（默认）或 `true` | 所有 MCP 工具延迟加载，按需通过 `ToolSearch` 获取 |
| `auto` | 阈值模式：工具定义总大小低于上下文窗口 **10%** 时预加载，达到或超过 10% 时切换为延迟加载 |
| `auto:N` | 自定义阈值百分比（`N` 取 `0`–`100`），如 `ENABLE_TOOL_SEARCH=auto:5` |
| `false` | 关闭延迟加载，启动时一次性把所有 MCP 工具定义放入上下文 |

也可以在 `settings.json` 的 `permissions.deny` 中加入 `"ToolSearch"` 禁用检索工具，但请求仍可能携带 `defer_loading` 占位字段。

长度截断与单服务豁免规则：
- **描述截断上限**：`server instructions` 与预加载工具的描述默认在 **4,096 字符**处截断（v2.1.296 前为 2,048 字符），经由 Tool Search 按需加载的工具描述上限为 **16,384 字符**；**v2.1.280+** 可通过 `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` 统一修改这两个上限。
- **单服务覆盖**：在服务配置中设 `"alwaysLoad": true` 可豁免延迟加载（同时会让启动等待该服务就绪，受 5 秒连接超时限制）；设 `"alwaysLoad": false`（**v2.1.287+**）则强制延迟加载，即使工具自身带有 `_meta["anthropic/alwaysLoad"]: true` 也会被覆盖。

### 2. 自定义网关（`ANTHROPIC_BASE_URL`）兼容性

使用自定义网关时，Tool Search 的默认行为在近期版本发生过重要变化：

- 自 **v2.1.304** 起，即使配置了 `ANTHROPIC_BASE_URL` 网关，Tool Search 也**默认开启**，请求体会自动携带 `defer_loading` 工具字段、`tool_reference` 内容块以及对应的 `anthropic-beta` 请求头（v2.1.304 之前在网关模式下默认关闭）。
- 自 **v2.1.305** 起，如果网关返回 `400` 或 `422`（常见报错如 `Extra inputs are not permitted` 并指向 `defer_loading` 或 `tool_reference`），Claude Code 会自动剥离 Tool Search 相关字段并重试一次该请求（但后续轮次仍可能再次尝试）。
- 若所用网关或上游代理不透传这些 Beta 请求头和字段，建议直接在 `settings.json` 的 `env` 中关闭：

```json
{
  "env": {
    "ENABLE_TOOL_SEARCH": "false"
  }
}
```

注意：如果同时设置了 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`，Tool Search 会被强制关闭，且用户手动设置 `ENABLE_TOOL_SEARCH=true` 也无法覆盖（组织托管配置在 **v2.1.227+** 中可覆写）。

### 3. 插件 MCP 工具命名与权限 / Hook 匹配

普通 MCP 工具的完整名称为 `mcp__<server>__<tool>`；而通过插件引入的 MCP 服务，工具名会拼接插件名与服务键名：

```text
mcp__plugin_<plugin-name>_<server-name>__<tool-name>
```

其中除 `A-Z`、`a-z`、`0-9`、`_`、`-` 之外的字符都会被替换为 `_`。在编写 `permissions` 规则、Skill 的 `allowed-tools`、子代理 `tools` 白名单或 Hook `matcher` 时，**必须使用带 `plugin_` 前缀的完整名称**；如果只写 `mcp__database-tools__.*`，对插件提供的同名服务不会生效。同时，任何 MCP 工具完整名称超过 **128 字符**都会被自动排除出模型工具列表。

---

## 四、超时控制、自动后台化与输出限制

### 1. 超时与自动后台化参数

| 环境变量 / 配置字段 | 默认值 | 作用说明 |
|---|---|---|
| `MCP_TIMEOUT` | — | 服务启动连接超时（毫秒），如 `MCP_TIMEOUT=10000` |
| 服务级 `timeout` 字段 | — | 单个服务的工具调用硬超时（毫秒），低于 `1000` 会被忽略 |
| `MCP_TOOL_TIMEOUT` | 约 28 小时 | 全局工具调用墙钟上限（毫秒），优先级低于服务级 `timeout` |
| `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` | 远程 5 分钟 / stdio 30 分钟 | 无响应也无进度通知时的空闲超时（毫秒）；设 `0` 关闭 |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | 120000（2 分钟） | 主会话工具调用超过该时间自动转入 `/tasks` 后台；设 `0` 让 Claude 原地等待 |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | — | 设为 `1` 时关闭所有自动后台化与后台命令 |

补充限制：
- 对 HTTP / SSE / connector 服务，Claude Code 还会计算一个首字节请求定时器，取 `60 秒`、`生效的 tool timeout`、`MCP_TIMEOUT` 三者中的最大值（未设置 `MCP_TOOL_TIMEOUT` 时的 28 小时默认值不参与比较）。
- **v2.1.304+** 在协议 `2026-07-28`（v2 运行时）下支持服务端 **MCP Tasks**：远程服务上的长任务在退出 Claude Code 后仍会在服务端继续执行，后续可通过 `claude --resume` 重新跟踪；而本地 stdio 服务的任务会随进程退出终止。

### 2. 输出体积限制与落盘机制

为防止单次工具返回撑爆上下文，Claude Code 设置了多层阈值：

- **10,000 token**：记录查看器中提示输出过大的警告。
- **25,000 token（`MAX_MCP_OUTPUT_TOKENS` 默认值）** 或 **50,000 字符（纯文本无图）**：超限后把完整结果写入 `~/.claude/projects/` 会话的 `tool-results` 目录，对话中只保留文件路径引用供 Claude 按需读取。注意 `MAX_MCP_OUTPUT_TOKENS` 不影响 50,000 字符阈值；只有服务端在工具定义中声明 `_meta["anthropic/maxResultSizeChars"]` 才能单工具放宽，硬上限为 **500,000 字符**。
- **错误文本截断**：工具返回 `isError: true` 且长度超过约 11,000 字符时，仅保留首尾各 5,000 字符。
- **传输体积硬上限**：HTTP/SSE 单个响应体（解压后）及 WebSocket 单条消息均限制为 **16 MiB**，超出直接失败或断开连接。
- **图片返回**：**v2.1.283+** 会把工具返回的 PNG/JPEG/GIF/WebP 原图同时落盘到 `tool-results` 目录，并在内联展示之外把原始路径提供给 Claude。

### 3. OAuth 与 `headersHelper` 动态认证要点

- **固定回调端口与预置应用**：遇到不支持动态客户端注册（DCR）的服务，可用 `--callback-port` 固定本地回调端口（**v2.1.231** 已修复 v2.1.229 误用 `127.0.0.1` 导致回调 URI 不匹配的问题，恢复为 `http://localhost:PORT/callback`），并配合 `--client-id` 与 `--client-secret`（或环境变量 `MCP_CLIENT_SECRET`）传入预置凭据。
- **认证网关后的 OAuth**：**v2.1.299+** 支持在配置了网关自定义头（如 `X-API-Key`）的前提下，将非 `Authorization` 的自定义头一并附加到同源 OAuth 登录与刷新请求中。
- **`headersHelper` 动态取密**：可指定脚本或内联命令向 stdout 输出 JSON 字符串键值对（超时 10 秒），动态头会覆盖同名的静态 `headers`；如包含 `Authorization`，则会跳过 OAuth 流程。在项目 `.mcp.json` 或 `local` 作用域中，**v2.1.238+** 要求必须先信任项目目录才会执行 `headersHelper`；且来自项目 `.mcp.json` 或插件的 `headersHelper` 在运行时会自动剥离包含 `TOKEN`、`SECRET`、`PASSWORD`、`KEY`、`AUTH` 字样的环境变量。

---

## 五、6 个高频配置坑与排障命令

1. **`.mcp.json` 一直显示 `⏸ Pending approval` 或提示 `headersHelper not run`**
   - 原因：未在当前目录交互确认工作区信任，导致仓库内提交的 `enableAllProjectMcpServers` / `enabledMcpjsonServers` 被忽略，同时也拦截了项目级 `headersHelper`。
   - 解决：在项目目录直接运行 `claude` 接受工作区信任并审批服务；如需重选，执行 `claude mcp reset-project-choices`。

2. **在远程 MCP 的 `headers` 里写了 `${ANTHROPIC_API_KEY}`，连接报 401**
   - 原因：Claude Code 会把自身与云厂商凭据变量在远程服务的 `url` / `headers` 中置空（即使写了 `:-default` 也无效）。
   - 解决：将密钥导出为非保留变量名（如 `export MY_SERVER_TOKEN=...`），或改用独立本地 `headersHelper` 脚本读取。

3. **`claude mcp add` 命令报错或把服务参数吞掉**
   - 原因：stdio 服务漏写 `--` 分隔符导致 `--port` 等参数被 Claude Code 自己解析；或者 `--env KEY=VAL` 后面紧跟服务名导致服务名被当成第二个环境变量；或是手动拼 JSON 时给了 `url` 却漏写 `"type": "http"`。
   - 解决：严格按 `claude mcp add -e K=V -t stdio <name> -- <cmd> [args]` 顺序书写，JSON 配置必须显式声明 `"type"`。

4. **配置 `ANTHROPIC_BASE_URL` 自定义网关后，接入 MCP 报 400 / 422 `Extra inputs are not permitted`**
   - 原因：v2.1.304+ 在网关模式下默认开启 Tool Search，请求带了 `defer_loading` 和 `tool_reference`，部分网关会拦截。
   - 解决：升级至 **v2.1.305+** 让客户端自动降级重试，或在 `settings.json` 的 `env` 中显式配置 `"ENABLE_TOOL_SEARCH": "false"`。

5. **切到 API Key 或自定义网关后，`claude.ai` connectors 全部消失**
   - 原因：`claude.ai` connectors 仅在激活认证方式为 `claude.ai` 订阅登录（`/login`）时拉取；只要设置了 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、`apiKeyHelper`、第三方云厂商或 `CLAUDE_CODE_OAUTH_TOKEN`，connectors 都不会加载。
   - 解决：在会话内运行 `/status` 核对当前生效的认证方式，必要时取消环境变量后重新 `/login`。

6. **工具已连接但 Claude 看不到，或 Schema 报 400**
   - 原因：完整工具名超过 128 字符被静默跳过；或顶层属性名不符合 `1–64` 位 ASCII（字母、数字、`_`、`.`、`-`）规范、未通过 JSON Schema draft 2020-12 校验；若是插件提供的 MCP，则可能是权限/Hook 规则漏写了 `mcp__plugin_<plugin>_<server>__<tool>` 前缀。
   - 解决：在会话内运行 `/mcp` 查看每项服务的实际可用工具数与完整工具名，配合调试日志定位被跳过的工具。

常用排障命令：

```bash
# 1. 检查所有服务状态、隐藏空格警告、缺失环境变量告警与冲突作用域
claude mcp list

# 2. 查看单个服务的详细报错（Issue 行）与实际配置（不含明文密钥）
claude mcp get <name>

# 3. 仅开启 MCP 模块调试输出
claude --debug=mcp

# 4. 将完整调试日志写入文件，检索被跳过的变量或 Schema 拒收原因
claude --debug-file /tmp/claude-debug.log
```

会话内可配合 `/mcp`（查看连接与认证状态）、`/context`（查看工具是否处于 `deferred` / `loaded on-demand` 状态）和 `/tasks`（查看自动后台化的调用与远程 MCP 任务）交叉排查。

---

## 参考资料

以下内容核对于 2026 年 12 月：

- [Connect Claude Code to tools via MCP (Claude Code Docs)](https://code.claude.com/docs/en/mcp)
- [Model pricing (Anthropic Docs)](https://platform.claude.com/docs/en/about-claude/pricing)
