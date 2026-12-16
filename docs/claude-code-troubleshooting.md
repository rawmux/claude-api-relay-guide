# Claude Code 配置诊断、性能排障与常见报错实战指南

在项目里同时配置了 `CLAUDE.md`、分层 `settings.json`、Hooks、MCP 服务器、Skills 与自定义网关后，经常会出现「规则写了却没生效」「对话跑着跑着卡在自动压缩循环」「内存报警」「切模型或过网关报 400」等问题。排查这类故障最省时间的做法是先用内置诊断命令看清实际加载状态，再用安全模式做二分隔离，而不是直接重装或盲改配置。

本文依据 Claude Code 官方文档编写（命令、环境变量、阈值与版本号核对于 **2026 年 12 月**），覆盖配置加载诊断、干净环境二分排查、性能与终端异常、自动重试机制以及高频运行时报错的完整排查路径。

---

## 一、先看实际加载了什么：9 个内置诊断入口

当 Claude 忽略某条规范，或刚配好的 Hook / MCP / Skill 没有生效，常见原因只有三类：文件根本没被加载、从意料之外的路径加载了、或者被更高优先级的配置覆盖了。先用内置命令确认运行时的真实状态：

| 命令 | 运行位置 | 查看内容与用途 |
|---|---|---|
| `/context` | 会话内 | 按类别展示上下文占用：系统提示词、内置工具、MCP 工具、自定义子代理（含来源）、记忆文件、Skills（含 `/skills` 不列出的内置 Skill）和对话消息 |
| `/context all` | 会话内 | 全屏渲染模式下 `/context` 会折叠明细，执行 `/context all` 可展开逐项清单 |
| `/memory` | 会话内 | 查看用户与项目作用域的所有记忆文件路径（可直接打开编辑）、Auto Memory 目录及开关 |
| `/skills` | 会话内 | 列出项目、用户与插件来源的可用 Skills 及触发标记 |
| `/hooks` | 会话内 | 查看当前生效的 Hook 定义（修改 `settings.json` 后可重跑刷新视图） |
| `/mcp` | 会话内 | 查看各 MCP 服务器连接状态、工具数量及重连入口 |
| `/permissions` | 会话内 | 查看合并解析后当前生效的 `allow` / `deny` 权限规则 |
| `/status` | 会话内 | 查看当前生效的配置来源，确认是否存在组织级托管配置（managed settings） |
| `/doctor` / `claude doctor` | 会话内 / 终端 | `/doctor` 做全面体检并给出可确认应用的修复建议（安装状态、无效配置、未用扩展、同目录重名子代理、冗余 `CLAUDE.md`）；终端直接运行 `claude doctor` 则在不启动会话的前提下打印只读诊断结果 |
| `/debug [问题描述]` | 会话内 | 为当前会话开启调试日志，并让 Claude 结合日志输出与配置路径协助排查 |

排查 `CLAUDE.md` 没生效时，注意两条容易误判的机制：

1. **子目录 `CLAUDE.md` 按需加载**：从仓库根目录启动时，子目录里的 `CLAUDE.md` 不会出现在初始 `/context` 列表里，只有当 Claude 实际读取该子目录下的文件时才会加载。
2. **指令生效边界不同**：如果 `/context` 确认文件已加载但 Claude 仍未严格遵守，通常说明指令过于模糊、与其他文件冲突或文件过长稀释了注意力。`CLAUDE.md` 适合写团队约定、构建命令和目录分工；涉及必须硬性阻止的操作，应改用 [权限规则](claude-code-permissions.md) 或 [Hooks](claude-code-hooks.md)。

---

## 二、二分隔离：用安全模式与干净配置定位根因

不确定问题出在哪个扩展、Hook 还是全局配置时，按两步隔离，通常两分钟就能锁定来源。

### 第一步：启动 `--safe-mode`

```bash
claude --safe-mode
```

安全模式会关闭当前用户的几乎所有自定义项，同时保留认证、模型选择、内置工具和权限系统正常运作：

- **会被关闭的用户自定义项**：`CLAUDE.md`、Skills、Plugins、Hooks、MCP 服务器、自定义命令与子代理、自定义 Output Styles、自定义快捷键、Auto Memory、Workflows、自定义主题、LSP 服务器、状态栏与文件补全命令。
- **组织托管配置（managed settings）的特殊行为**：安全模式下仍会保留托管策略、托管状态栏与文件补全命令、托管 Hooks，以及 v2.1.326 起强制启用插件里的 Hooks 和组织 Mods；但托管的 Skills、`CLAUDE.md`、MCP 服务器，以及强制启用插件里的 Skills/代理/命令/MCP 都会关闭。

如果在 `--safe-mode` 下问题消失，说明根因就在上述关闭项之中，回到第一节用 `/context`、`/hooks`、`/mcp` 逐项排查即可。

### 第二步：用独立 `CLAUDE_CONFIG_DIR` 彻底隔离配置

如果 `--safe-mode` 下问题依然存在，或者怀疑 `settings.json` 本身有异常，就用全新空目录和独立配置目录启动一次零配置会话：

**Bash / Zsh（macOS / Linux）：**

```bash
mkdir -p ~/claude-clean/empty && cd ~/claude-clean/empty
CLAUDE_CONFIG_DIR=~/claude-clean/config claude --setting-sources user
```

**PowerShell（Windows）：**

```powershell
New-Item -ItemType Directory -Force "$HOME/claude-clean/empty" | Out-Null
Set-Location "$HOME/claude-clean/empty"
$env:CLAUDE_CONFIG_DIR = "$HOME/claude-clean/config"
claude --setting-sources user
# 测完后恢复默认配置目录：
# Remove-Item Env:CLAUDE_CONFIG_DIR
```

说明：
- `--setting-sources user` 会屏蔽项目级的 `.claude/settings.json`、`CLAUDE.md` 和 `.mcp.json`；首次启动出现初始化向导即表示干净目录已生效（托管配置仍会生效）。
- **如果干净会话中问题消失**：把 `~/.claude.json` 和 `~/.claude/` 里的文件逐个拷进 `~/claude-clean/config` 复现定位；如果全部拷完都没复现，就在同一终端切回原项目目录去掉 `--setting-sources user` 运行 `CLAUDE_CONFIG_DIR=~/claude-clean/config claude`，确认是否为项目级配置触发。
- **如果干净会话中问题依旧**：运行 `/status` 检查组织托管策略，再排查 shell 环境变量（如 `ANTHROPIC_BASE_URL`、代理变量）或网络问题。

---

## 三、配置不生效高频坑速查表

绝大多数配置「写了没反应」都源于文件路径写错、字段格式不对或作用域覆盖。配置合并遵循固定优先级：**托管配置（managed） > CLI 参数 / 环境变量 > 本地配置（`settings.local.json`） > 项目配置（`.claude/settings.json`） > 用户配置（`~/.claude/settings.json`）**。

| 现象 | 常见原因 | 修复方式 |
|---|---|---|
| 全局 `permissions` / `hooks` / `env` 完全不生效 | 写进了 `~/.claude.json` | `~/.claude.json` 只存应用状态和界面开关；`permissions`、`hooks`、`env` 必须写在 `~/.claude/settings.json` |
| `settings.json` 改了但没起作用 | 同一个键在 `settings.local.json` 或环境变量里被覆写 | 用 `/status` 和 `env \| grep -E 'CLAUDE\|ANTHROPIC'` 排查更高优先级来源 |
| Hook 在 `/hooks` 里根本不显示 | 单独建了配置文件，或 `matcher` 写成了 JSON 数组 | 项目/用户 Hook 只能写在 `settings.json` 的 `"hooks"` 键下（仅插件支持独立 `hooks/hooks.json`）；`matcher` 必须是单个字符串。若 `PreToolUse`、`PermissionRequest` 或 `PreSkillShellCommand` 下的 `matcher` 写成数组，该文件里其他 Hook 也会全部停止加载 |
| Hook 显示了但从未触发 | `matcher` 工具名小写、拼写错误，或旧版本用逗号分隔 | 工具名严格区分大小写（如 `Bash`、`Edit`、`Write`、`Read`）；匹配多个工具用 `"Edit\|Write"`（逗号分隔 `"Edit,Write"` 仅在 v2.1.191 及以上等效，更早版本会当字面逗号处理导致永不匹配）。需要实时观测时启动 `claude --debug` |
| 会话运行中新建 `.claude/settings.json` 未热加载 | 客户端版本较旧 | v2.1.257 及以上支持在会话启动后新建 `.claude/` 目录并自动热加载；旧版本需升级或重启会话 |
| `.mcp.json` 里的 MCP 服务器全未加载 | 文件放在 `.claude/.mcp.json`，或顶层键误写成 VS Code 风格的 `servers` | 项目级配置必须放在仓库根目录 `.mcp.json`，顶层键为 `mcpServers`；`settings.json` 不会读取 `mcpServers` 键 |
| 项目 MCP 服务器已定义但被跳过 | 之前关掉或拒绝了一次性授权弹窗 | 在终端执行 `claude mcp reset-project-choices`，重启 Claude Code 并重新同意授权 |
| MCP 服务器在部分目录启动失败，或已连接但 0 个工具 | `command` / `args` 用了相对路径，或服务端启动异常无输出 | 相对路径按启动 `claude` 的工作目录解析，本地脚本应改用绝对路径；0 工具时先在 `/mcp` 点 **Reconnect**，再运行 `claude --debug=mcp` 查看 `~/.claude/debug/<session-id>.txt` 里的 stderr |
| stdio MCP 服务器读不到宿主环境变量 | Claude Code 向子进程透传环境时会剥离部分敏感/管理变量 | 在 `.mcp.json` 对应服务器的 `"env"` 块中显式声明所需变量 |
| Skill 在 `/skills` 中不出现 | 文件直接放在 `.claude/skills/name.md` | 必须使用目录结构：`.claude/skills/<name>/SKILL.md` |
| Skill 出现但 Claude 从不主动调用 | Frontmatter 设置了 `disable-model-invocation: true`（在 `/skills` 中带 `user-only` 标记），或 `description` 与提问不匹配 | 核对 `/skills` 标记与描述触发词，或手动用 `/<skill-name>` 调用 |
| 内置 Explore / Plan 或自定义子代理无视 `CLAUDE.md` | 内置 Explore 和 Plan 启动时默认跳过 `CLAUDE.md`；自定义子代理设置了 `omitClaudeMd` | 委派 Explore / Plan 时在提示词中重申关键约束；自定义子代理移除 `omitClaudeMd`，并把核心规则写进 agent 正文 |
| `Bash(rm *)` 拒绝规则拦不住 `/bin/rm` 或 `find -delete` | Bash 权限规则只匹配命令字面字符串，不解析底层可执行文件 | 对高危命令拦截改用 `PreToolUse` Hook |

---

## 四、性能、内存、压缩循环与终端异常排查

### 1. 高 CPU / 内存占用与 2.5GB 内存告警

在大仓库中长时间对话，进程堆内存（JS heap）超过 **2.5GB** 时会出现严重内存占用告警：

1. **常规释放**：重启 Claude Code 后用 `claude --continue` 在全新进程中续接会话；在非全屏模式下，执行 `/compact` 也能释放一部分内存，降回 2.5GB 以下后告警自动消失。
2. **长期预防**：大任务之间关闭重启进程；把体积庞大的构建产物目录（如 `dist/`、`build/`、`target/`）加入 `.gitignore`；用 `claude --safe-mode` 排除某个 MCP 服务器、插件或 Hook 的内存泄漏。
3. **定位内存泄漏（`/heapdump`）**：释放后仍持续上涨时，在会话内手动输入完整隐藏命令 `/heapdump`（该命令不会出现在命令菜单提示里）。它会在 `~/Desktop`（无 Desktop 目录的 Linux 在 `$HOME`）生成两个文件并打印汇总：
   - `<session-id>-diagnostics.json`：仅包含内存分布统计与泄漏指标（例如高增长率、异常多的打开句柄），不含对话内容和凭据，可用于提交 Issue。
   - `<session-id>.heapsnapshot`：JavaScript 堆快照，可用 Chrome DevTools 的 **Memory -> Load** 打开并按 **Retained Size** 排序自查（仅当汇总显示主要占用在 JS heap 时有效；若主要在原生内存，则依赖泄漏指标排查）。

> [!CAUTION]
> **严禁公开分享 `.heapsnapshot` 文件**：堆快照包含进程内的全部明文字符串，涵盖完整对话历史、代码片段与 API 凭据。向社区或 GitHub 提 Issue 时，只允许附带 `-diagnostics.json`。

### 2. 自动压缩陷入死循环（`Autocompact is thrashing`）

看到 `Autocompact is thrashing: the context refilled to the limit...` 说明自动压缩刚腾出空间，某个超大文件读取或工具输出又立刻把上下文撑爆，Claude Code 连续几次后主动中止，防止无效烧 token。

按以下顺序恢复：

1. **改成分片读取**：让 Claude 按行号范围或函数名读取大文件，避免整文件塞进上下文。
2. **带焦点手动压缩**：丢弃大块临时输出，例如：
   ```text
   /compact keep only the plan and the diff
   ```
3. **隔离大文件任务**：把扫描日志、分析超大产物这类任务交给 [Subagent](claude-code-subagents.md)，在独立上下文窗口执行。
4. **检查 1M 模型压缩窗口**：运行 `/autocompact`，如果当前显示 `auto (400k tokens)` 且使用支持 1M 上下文的模型，可执行 `/autocompact 1M` 提高自动压缩阈值后再重发请求。
5. **直接清场**：不再需要历史对话时执行 `/clear`。

如果执行 `/clear` 后很快再次触发，立刻运行 `/context` 对比 `Messages` 行与上方所有固定开销行（系统提示词、MCP 工具、记忆文件、Skills）：若 `Messages` 最大，说明新对话里仍有超大工具输出；若上方各项合计过大，说明启动常驻上下文已挤占空间，需用 `/mcp disable <name>` 关闭闲置 MCP 并精简 `CLAUDE.md`。

### 3. 文件搜索漏结果与 WSL 慢盘问题

如果内置搜索工具或 `@file` 补全经常找不到项目里的文件，通常是随包附带的 `ripgrep` 在当前系统环境运行异常。可以改用系统包管理器安装的 `ripgrep`：

```bash
# macOS
brew install ripgrep

# Ubuntu / Debian
sudo apt install ripgrep

# Alpine / Arch / Windows (winget)
# apk add ripgrep | pacman -S ripgrep | winget install BurntSushi.ripgrep.MSVC
```

然后在 `~/.claude/settings.json`（或 shell 环境变量）中关闭内置版本：

```json
{
  "env": {
    "USE_BUILTIN_RIPGREP": "0"
  }
}
```

运行 `claude doctor`，确认 `Search` 一行显示的是系统 `ripgrep` 的路径，不再是 `OK (bundled)`。

**WSL 用户注意**：把项目放在 Windows 挂载路径 `/mnt/c/` 下跨文件系统读盘会明显拖慢搜索甚至漏匹配，且 `claude doctor` 此时仍会显示 `Search: OK`。建议将代码仓迁移到 WSL 自身的 Linux 文件系统（如 `/home/<user>/`），或在 Windows 原生环境运行 Claude Code。

### 4. 终端乱码、长表截断与剪贴板失效

| 终端 / 交互异常 | 原因与版本说明 | 解决办法 |
|---|---|---|
| VS Code / Cursor / Devin Desktop 集成终端字符花屏或方块乱码 | 集成终端 GPU 渲染器兼容问题 | 会话内执行 `/terminal-setup` 将 `terminal.integrated.gpuAcceleration` 设为 `"off"` 并重载窗口 |
| 启动冒出 `>0q` 或退出冒出 `>4m` | 终端基于旧版 VTE 库（< 0.53）无法识别控制序列 | 升级 Claude Code 到 **v2.1.301** 及以上；或用 `echo $VTE_VERSION` 检查（小于 `5300` 表示旧版 VTE），升级/更换终端 |
| 全屏模式下鼠标滚轮每次只滚一行 | 全屏渲染由 Claude Code 自行接管滚动 | 执行 `/scroll-speed` 调大步长或设置 `CLAUDE_CODE_SCROLL_SPEED`；也可用 `PgUp`/`PgDn` 半屏翻页，或 `/tui default` 切回经典渲染器（JetBrains 终端下滚轮速度配置不生效） |
| 超过 200 行的 Markdown 表格被截断 | v2.1.208 起终端仅渲染前 200 行以防恢复会话卡死 | 完整表格仍在对话中，执行 `/copy` 可复制全部行，或让 Claude 直接写入文件 |
| 开启沙箱后 `pbcopy` / `xclip` / `wl-copy` 静默失败 | 沙箱内命令无法访问宿主剪贴板，单加 `excludedCommands` 对管道调用也未必生效 | 让 Claude 把内容输出在回复中，再执行 `/copy`（由主进程写入剪贴板并同步落盘打印文件路径） |
| 通过 SSH 远程使用时 `/copy` 没进入本地剪贴板 | 远程环境通过 OSC 52 转义序列回传，部分终端默认拦截或不支持（macOS Terminal.app 不支持；iTerm2 需在 Settings -> General -> Selection 中开启剪贴板访问） | 拖拽选中时按住终端原生选择键（Terminal.app 按 `Fn`，iTerm2 按 `Option`）再 `Cmd+C`；或在远端设置 `CLAUDE_CODE_DISABLE_MOUSE=1` |

---

## 五、自动重试机制与超时参数调优（含自定义网关）

遇到网络抖动、限流或 5xx 时，Claude Code 会在报错前自动执行指数退避重试，默认最多 **10 次**。弄清哪些会重试、哪些不会重试，能避免在自定义网关或 CI 场景里误判卡死。

### 1. 哪些失败会自动重试，哪些立刻中止

**会自动重试的场景：**
- **首字前错误**：在任何响应流输出前收到的 5xx、529 Overloaded 或请求超时。
- **思考完成但未输出正文/工具前的故障**：v2.1.284 起，思考结束但尚未开始文本或工具调用时遇到服务端错误或断连，最多快速重试 **2 次**；若持续断连则报错 `Connection lost before a response was produced`（电脑休眠触发则显示 `Your computer went to sleep before a response was produced`）。
- **流卡住或首字节超时**：收到响应头后一直无流式内容，最多重流 1 次；连响应头都未在首字节截止时间内返回时，中止并按配额重发。
- **临时 `429` 限流**：常规速率限制会退避重试（v2.1.199 起 claude.ai 订阅的普通 429 也会重试）；**但网关的消费额度上限 429 不会重试**。
- **`input + max_tokens` 超上下文窗口**：自动调低 `max_tokens` 后重试，无法再缩减时转为压缩（v2.1.218 修复了思考预算超窗反复重试问题）。
- **工具调用格式解析失败**：模型声明调用工具但未输出有效调用时，最多追问重试 **2 次**（v2.1.307 起，之前为 1 次）。
- **`apiKeyHelper` 返回 401/403**：自动重新执行凭证脚本拿新 Key 并重试；AWS / Google Cloud 过期凭证清缓存后最多重试 2 次（v2.1.228+）。

**不会重试的场景：**
- **TLS 证书校验失败**：如自签代理、缺 `NODE_EXTRA_CA_CERTS` 或证书过期，v2.1.199 起首次即报错不空转（瞬时 TLS 握手超时仍会重试）。
- **已产出文本或工具调用后中途断流**：为避免重复执行副作用工具，Claude Code 保留已完成输出并提示 `The response above may be incomplete`（v2.1.199 起不再整轮丢弃），由用户决定是否继续。
- **企业策略拦截（Inference hooks）**：v2.1.239 起直接返回拒绝信息，不重试也不切 fallback 模型。
- **响应头标记 `x-should-retry: false`**：v2.1.311 起即使开了 Watchdog 也会尊重该头停止重试。

### 2. 自定义网关下的 `Waiting for API response` 横幅

当请求发出后超过等待阈值仍无数据返回，界面会出现 `Waiting for API response` 提示：
- 直连 Anthropic 官方 API：默认 **20 秒**出现（v2.1.185 之前为 10 秒）。
- 配置了自定义 `ANTHROPIC_BASE_URL`（第三方网关）、Claude apps gateway 或 `ANTHROPIC_AWS_BASE_URL`：**v2.1.309 及以上放宽到 45 秒**。如果你的网关在模型思考阶段频繁闪现该提示，先升级到 v2.1.309+。

### 3. 重试与超时环境变量参考

| 环境变量 | 默认值 | 作用与版本要求 |
|---|---|---|
| `CLAUDE_CODE_MAX_RETRIES` | `10` | 重试次数，普通模式上限 `15`；CI/脚本想快速失败可调低（如 `2`）。开启 `CLAUDE_CODE_RETRY_WATCHDOG=1`（v2.1.199+）后上限解除，非容量类瞬时错误默认最多 300 次 |
| `CLAUDE_CODE_RETRY_WATCHDOG` | 未设置 | 设为 `1` 时，无人值守任务遇到 `429` / `529` 会突破 `CLAUDE_CODE_MAX_RETRIES` 持续等待重试；遇到消费上限 429、额度耗尽（无超额响应头）或 `x-should-retry: false`（v2.1.311+）时停止 |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` | 不限 | 配合 Watchdog 使用，单个请求等待 `429` / `529` 的最长毫秒数（需 v2.1.295+） |
| `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` | `500` | 收到 `529` 时的初始退避毫秒数，最高可设 `32000`（需 v2.1.292+；Watchdog 和 Fast Mode 下无效） |
| `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` | `32000` | `529` 退避封顶毫秒数，最高可设 `300000`（超 `64000` 需 v2.1.323+，该变量需 v2.1.296+） |
| `API_TIMEOUT_MS` | `600000` | 单次请求等待响应头的超时（默认 10 分钟），不限制已开始流式输出的总时长。设为 `0` 关闭该超时（v2.1.305 前设 `0` 可能导致立刻超时），但不关闭首字节截止与流空闲看门狗；本地非流式尝试仍受 300 秒上限约束 |
| `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS` | 未设置 | 流式请求首字节截止时间（毫秒，范围会被夹在 10 秒到 30 分钟之间，且每 32KB 请求体自动追加 1 秒；需 v2.1.242+） |
| `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES` | 未设置 | 非流式请求超时后的重发上限，设为 `0` 可避免大响应反复超时空等（需 v2.1.285+） |

**实用配置模板：**

```bash
# 场景 A：CI / 批处理脚本中希望快速暴露故障，不要卡等 10 次退避
export CLAUDE_CODE_MAX_RETRIES=2
export API_TIMEOUT_MS=180000

# 场景 B：夜间无人值守任务，遇到 429/529 自动熬过高峰但单次最多等 15 分钟
export CLAUDE_CODE_RETRY_WATCHDOG=1
export CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS=900000

# 场景 C：经过会缓冲整包响应的代理/网关，避免首字节误判超时
export API_TIMEOUT_MS=900000
export CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS=300000
```

---

## 六、高频运行时报错速查与修复

### 1. `API Error: 500` / `Repeated 529 Overloaded` / `No response from API`

- **500 / 502（含网关 HTML 错误页）**：
  - 先看 `status.claude.com` 或网关状态页；原始提问留在对话里，直接回复 `try again` 即可重跑。
  - 若指向自定义 `ANTHROPIC_BASE_URL` 时**每次请求都 500**，重点排查网关是否拦截了 Tool Search 字段：v2.1.304 起网关连接默认发送 `defer_loading` 工具字段、`tool_reference` 块及对应的 `anthropic-beta` 请求头（此前默认关闭）。
- **Repeated 529 Overloaded**：
  - 529 属于服务端容量拥堵，不消耗你的配额。容量按模型独立统计，可直接执行 `/model` 切到另一款模型继续工作。
- **No response from API（例如 `waited 3m, then 10m on the retry`）**：
  - 说明流式请求连响应头都没在首字节窗口内收到。如果首次超时但重试成功，调大 `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS`；如果代理会攒完整个响应再一次性下发，需同时调大 `API_TIMEOUT_MS`。

### 2. `Prompt is too long` / `Context limit reached`

互动会话中通常显示为 `Context limit reached · /compact or /clear to continue`（关闭自动压缩时会附带 `auto-compact is off · /config to turn it on`，v2.1.235+）。排查分三种情况：

1. **带原因后缀 `automatic compaction failed: <错误>`（v2.1.229+）**：说明自动压缩本身因认证、模型不可用或网络失败，必须先修好后缀里指明的底层错误，手动 `/compact` 才会成功。
2. **单轮对话无法压缩（`Not enough messages to compact.`）**：说明对话只有一轮，没有更早的轮次可以总结。按提示里的 token 拆分判断：若是当前粘贴/附件太大，执行 `/clear` 后精简输入；若是系统提示词与工具定义占满，运行 `/context` 后用 `/mcp disable <name>` 关掉无关 MCP 并缩减 `CLAUDE.md`。
3. **自定义网关误按 200K 窗口提前截断**：使用自定义 `ANTHROPIC_BASE_URL` 且模型名不被内置表识别时，需升级到 **v2.1.299** 及以上，或按官方模型配置显式声明该模型的真实上下文窗口。另外，v2.1.305 在挂载大量 MCP 工具直连 API 时，该错误可能掩盖原始 400/422，升级到 **v2.1.306** 以上即可看到真实报错。

### 3. `Extra inputs are not permitted`（自定义网关高频 400）

常见报错形态：

```text
API Error: 400 ... context_management: Extra inputs are not permitted
```

**原因**：Claude Code 会成对发送实验性请求体字段（如 `context_management`、`defer_loading`、`tool_reference`）与启用它们的 `anthropic-beta` 请求头。如果网关只转发了请求体却丢弃了 `anthropic-beta` 头，或把 Anthropic 格式转到了字段不兼容的上游，就会直接触发 400。

**修复步骤**：
1. 优先在网关侧放行并原样透传 `anthropic-beta` 请求头。
2. 升级 Claude Code：v2.1.304 起遇到 `context_management` 报错会自动去掉该字段重发一次；v2.1.305 起遇到 `defer_loading` / `tool_reference` 报错也会自动去掉 Tool Search 字段重发一次。
3. 临时兜底：在启动前或 `settings.json` 的 `env` 中关闭实验性 Beta 字段：
   ```bash
   export CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1
   ```

### 4. `thinking.type.enabled is not supported for this model`

常见报错形态：

```text
API Error: 400 ... "thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

**原因**：本地 Claude Code CLI（或 Agent SDK）版本低于所选新模型的最低要求，仍在发旧式 `thinking.type.enabled` 参数。

| 目标模型 | 最低 Claude Code CLI 版本 | Agent SDK 最低版本（TypeScript / Python） |
|---|---|---|
| Claude Opus 4.7 | `v2.1.111` | 请升级至对应最新版 |
| Claude Opus 4.8 | `v2.1.154` | TS `v0.3.154` / Python `v0.2.88` |
| Claude Sonnet 5 | `v2.1.197` | TS `v0.3.197` |
| Claude Opus 5 | `v2.1.219` | TS `v0.3.219` |
| Claude Opus 5.5 | `v2.1.280` | TS `v0.3.280` |
| Claude Sonnet 5.5 | `v2.1.284` | TS `v0.3.284` |

**修复**：运行 `claude update` 并重启。注意如果当前订阅在 `stable` 发布通道，最新稳定版可能仍低于上表要求，需切到 `latest` 通道再更新；暂时无法升级时，先用 `/model` 切回 Opus 4.6 或 Sonnet 4.6。

### 5. 思考与输出上限类 400 报错

| 报错原文关键词 | 原因 | 修复方式 |
|---|---|---|
| `Effort 'xhigh' isn't available with thinking turned off` | 关闭了思考（如设了 `MAX_THINKING_TOKENS=0` 或 `"alwaysThinkingEnabled": false`），但 `effort` 设得高于 `high` | 执行 `/effort high`（非交互模式 `--effort high`）降档，或取消禁用思考的环境变量与配置 |
| `max_tokens must be greater than thinking.budget_tokens` | 思考预算大于等于最大输出长度，正文没有剩余额度 | 调高 `CLAUDE_CODE_MAX_OUTPUT_TOKENS`，使其严格大于思考预算 |
| `exceeded the ... output token maximum` | 回复触及输出上限被截断；若提示 `64000 output token maximum for a request sent without streaming`，说明流式失败后回退到了非流式请求，硬上限固定为 64,000（环境变量无法提高） | 已输出部分仍在上下文中，交互模式回复 `continue` 续写；常规场景可调高 `CLAUDE_CODE_MAX_OUTPUT_TOKENS` 或拆分任务分批输出 |

### 6. `Tool use or thinking block mismatch`（历史记录块错位）

以下几种 400 都表示对话历史里的 `tool_use`、`tool_result` 或 `thinking` 块序列已不一致：
- `API Error: 400 due to tool use concurrency issues. Run /rewind to recover the conversation.`
- `API Error: 400 orphaned tool_result in conversation history.`
- `API Error: 400 duplicate tool_use ID in conversation history.`
- `API Error: 400 ... unexpected tool_use_id found in tool_result blocks`
- `API Error: 400 ... thinking blocks ... cannot be modified`

**修复**：
- 若正在使用 Opus 4.7 / Opus 4.8，先执行 `claude update`（v2.1.156 之前的版本可能在正常工具调用中触发该 bug，且 `/rewind` 无法清除）。
- 在会话内执行 `/rewind`（或连续按两次 `Esc`）回退到出错轮次之前的检查点继续对话。

---

## 七、日常排障最短路径清单

遇到问题按以下 4 步走，90% 以上能在 5 分钟内定位：

1. **先做体检**：终端跑 `claude doctor`，会话内跑 `/status` 和 `/context`（全屏用 `/context all`），看版本、配置来源和上下文占用。
2. **定向查模块**：规范没生效看 `/memory`，钩子不跑看 `/hooks` + `claude --debug`，工具缺失看 `/mcp` + `claude --debug=mcp`（日志在 `~/.claude/debug/<session-id>.txt`）。
3. **二分隔离**：先跑 `claude --safe-mode`；仍复现再跑 `CLAUDE_CONFIG_DIR=~/claude-clean/config claude --setting-sources user`，立刻区分是配置问题还是网络/网关/版本问题。
4. **看版本号对症升级**：许多网关兼容性（`anthropic-beta` 自动降级重发、45 秒网关等待横幅）、新模型 `thinking.type.adaptive` 和自动压缩修复都集中在 `v2.1.199` 到 `v2.1.326` 之间，先跑 `claude --version` 核对版本能省去大量排查时间。

---

## 参考资料

- [Debug your configuration（Claude Code 官方文档）](https://code.claude.com/docs/en/debug-your-config)
- [Troubleshooting（Claude Code 官方文档）](https://code.claude.com/docs/en/troubleshooting)
- [Error reference（Claude Code 官方文档）](https://code.claude.com/docs/en/errors)
- [Claude Code 接入自定义网关 / Base URL](claude-code-gateway.md)
- [Claude Code 会话恢复、分支与 Checkpoint 回溯实战指南](claude-code-sessions.md)
