# Claude Code 权限模式与细粒度规则：6 种模式、规则语法与常见隐形坑

在 `CLAUDE.md` 中写「不要动 `.env`」或「禁止执行 `git push`」，本质上是提示词层面的软引导，模型在长上下文或复杂任务中仍可能忽略。Claude Code 真正具备强制力的防线是客户端侧的**权限系统（Permissions）**：通过**权限模式**设定基础审批策略，再叠加 `deny` / `ask` / `allow` 细粒度规则与沙盒隔离，在工具实际执行前完成确定性拦截。

本文依据 Claude Code 官方权限文档（内容与版本号核对于 **2026 年 12 月**），梳理 6 种权限模式的行为差异、规则语法与路径锚点、可直接复制的 `settings.json` 配置模板，以及实际使用中最容易踩中的隐形坑。

---

## 一、6 种权限模式对比与启动优先级

Claude Code 提供 **6 种**权限模式（在 CLI、VS Code、Desktop 等界面均可切换；CLI 接收 `manual` 作为 `default` 的别名）：

| 模式值 | 界面标签（CLI / VS Code） | 无需确认即可执行的操作 | 受保护路径写入（如 `.git`、`.claude`） | 适用场景 |
|---|---|---|---|---|
| `default`（别名 `manual`） | Manual | 工作目录内的只读操作、无需审批的工具（如启动子代理） | 弹窗确认 | 敏感操作、不熟悉的新仓库 |
| `acceptEdits` | Accept edits / Edit automatically | 读取、工作目录内文件编辑，以及常见文件系统命令（`mkdir`、`touch`、`mv`、`cp`、`rm`、`rmdir`、`sed`） | 弹窗确认 | 本地快速迭代，事后通过编辑器或 `git diff` 统一审阅 |
| `plan` | Plan | 只读探索；当 `auto` 模式可用且 `useAutoModeDuringPlan` 开启（默认）时，分类器批准的命令也可运行 | 有可用 `bypassPermissions` 的终端中可放行；否则交由分类器或弹窗 | 动手改代码前先做调研与方案设计 |
| `auto` | Auto | 所有常规操作（由后台分类器模型在执行前审查高风险动作，拦截越权或外发操作） | 交由分类器裁决 | 长任务执行，减少频繁弹窗打断 |
| `dontAsk` | Don't ask（仅 CLI 启动参数或配置） | 工作目录内只读操作 + `permissions.allow` / Hook 明确预授权的工具；其余会触发弹窗的操作**全部自动拒绝** | 自动拒绝 | CI 流水线、严格白名单脚本 |
| `bypassPermissions` | Bypass permissions | 几乎全部操作（仅少量硬性安全底线例外） | 直接允许 | **仅限**容器、VM 等无外网或隔离环境 |

### 1. 会话启动时的模式决定顺序

新建终端会话时，Claude Code 按以下优先级决定初始模式（最先命中者生效）：

1. **CLI 启动参数**：`--permission-mode <mode>` 或 `--dangerously-skip-permissions`（等价于 `--permission-mode bypassPermissions`）。
2. **配置文件中的 `permissions.defaultMode`**：按配置作用域优先级生效。
   - **关键限制**：如果在项目级 `.claude/settings.json` 或本地级 `.claude/settings.local.json` 中设置 `"defaultMode": "auto"` 或 `"defaultMode": "bypassPermissions"`，**不会生效**（设 `auto` 会回退到内置默认，设 `bypassPermissions` 会退回 `default`）。这两个值必须写在用户级 `~/.claude/settings.json` 或组织托管配置中。VS Code 扩展启动对话时也不会读取项目级 `.claude/settings.json` 的 `defaultMode`。
3. **内置默认模式**：
   - 在 **v2.1.283+** 的交互式终端与 VS Code 会话中，内置默认模式为 `auto`（若组织设置了 `permissions.disableAutoMode: "disable"` 或当前模型不支持，则回退为 `default`）。
   - 在 **v2.1.302+** 中，非交互模式 `claude -p` 与 Agent SDK 未指定模式时默认以 `default` 启动：凡是需要确认的工具调用都会直接被拒绝，除非通过 `--allowedTools`、`permissions.allow`、`PreToolUse` Hook 放行，或显式传入 `--permission-mode auto`。

### 2. 运行中切换与常见搭配命令

- **终端内循环切换**：按 `Shift+Tab` 按 `default` -> `acceptEdits` -> `plan` 顺序切换；若当前会话启用了 `bypassPermissions`（含 `--allow-dangerously-skip-permissions`）或 `auto`，会依次追加在 `plan` 之后。`dontAsk` 不会出现在 `Shift+Tab` 循环中。
- **在 Bash 确认框直接切换**：在 `default` 或 `acceptEdits` 模式下遇到 Bash 弹窗（v2.1.247+，非 `ask` 规则或 Hook 强制弹窗）时，菜单会附带 `Yes, and switch to auto mode` 选项。

常用启动组合：

```bash
# 1. 保持手动确认，但开启 OS 级沙盒并启用沙盒内 Bash 自动放行（在会话内运行 /sandbox）
claude --permission-mode default

# 2. 先出方案再改代码
claude --permission-mode plan

# 3. CI / 非交互精确白名单模式（未列出的需审批操作一律拒绝）
claude -p "运行测试套件并报告结果" --permission-mode dontAsk --allowedTools "Bash(npm test)" "Read"

# 4. 非交互下启用 auto 模式分类器
claude -p "运行测试并修复失败用例" --permission-mode auto

# 5. 隔离容器内的完全无人值守模式（非 root 用户）
claude -p "<prompt>" --dangerously-skip-permissions
```

---

## 二、细粒度规则语法：`allow` / `ask` / `deny` 与优先级

在 `settings.json` 的 `permissions` 字段下，可以配置 `allow`（直接放行）、`ask`（每次弹窗确认，即使在 `auto` 模式下也有效）和 `deny`（强制禁止）三条规则列表。

### 1. 求值铁律：`deny` > `ask` > `allow`

Claude Code 严格按 **`deny` -> `ask` -> `allow`** 的顺序求值，**第一条命中的规则直接决定结果，规则写得再具体也无法推翻上层规则**：

- 如果全局或项目规则里有 `Bash(aws *)` 的 `deny` 规则，那么即便 `allow` 里写了更具体的 `Bash(aws s3 ls)`，依然会被拦截。
- 跨配置文件合并时同理：用户在 `~/.claude/settings.json` 配了 `deny`，项目 `.claude/settings.json` 里的 `allow` 也无法放行。
- **裸工具名 vs 带参数规则**：在 `deny` 中只写工具名（如 `Bash`、`WebFetch`、`mcp__*`）会把该工具从模型上下文中彻底移除，Claude 看不到它也无法调用（仅 `EndConversation` 例外）；写带括号的作用域规则（如 `Bash(rm *)`）则会保留工具，只在调用命中时拦截。

### 2. Bash 命令匹配与复合命令拆分

Bash 规则格式为 `Bash(模式)`，`*` 可匹配包含空格在内的任意文本，不写 `*` 则要求整条命令精确相等：

| 规则写法 | 会匹配 | 不会匹配 | 说明 |
|---|---|---|---|
| `Bash(npm run build)` | `npm run build` | `npm run build --watch` | 无通配符，精确匹配 |
| `Bash(npm run *)` | `npm run build`、`npm run` | `npm install` | 尾部空格加 `*` 同时匹配无参裸命令 |
| `Bash(ls *)` | `ls -la`、`ls` | `lsof` | 尾部有空格，不会误伤 `lsof` |
| `Bash(ls*)` | `ls -la`、`lsof` | — | 无空格，会把前缀相同的命令一并放行 |
| `Bash(git log * main)` | `git log --oneline main` | `git log main` | 中间 `*` 至少匹配这段字符；建议把 `*` 放在子命令之后 |

- **复合命令自动拆分**：Claude Code 能识别 `&&`、`||`、`;`、`|`、`|&`、`&` 与换行符。`Bash(npm test *)` 不会放行 `npm test && rm -rf build`，复合命令要求**每一个子命令**都获得允许（或属于内置只读命令）才能免弹窗运行；而 `deny` / `ask` 规则只要命中任意子命令（哪怕嵌套在子 Shell 或 `for` 循环中）就会触发。
- **内置包装器剥离**：匹配前会自动剥离 `timeout`、`time`、`nice`、`nohup`、`stdbuf`、`command`、`builtin`、zsh `noglob`、无选项参数的裸 `xargs`，以及已知安全的环境变量前缀（如 `NODE_ENV=test`）。但 `npx`、`direnv exec`、`devbox run`、`docker exec` 等开发运行器**不在**剥离名单内，需写具体规则如 `Bash(devbox run npm test)`。
- **内置只读命令集**：`ls`、`cat`、`echo`、`pwd`、`head`、`tail`、`grep`、`find`、`wc`、`which`、`diff`、`stat`、`du`、`cd` 及只读 `git` 命令在各模式下默认免弹窗（受 `blockReadsOutsideWorkingDirectories` 等全局开关约束）。注意超过 **10,000 字符**的命令因超出解析上限，会直接弹窗。
- **重定向与 `tee` 检查**：`>`、`>>`、`2>` 与 `tee` 写入目标会按 `Edit` 规则和受保护路径检查（`tee` 检查自 **v2.1.269+** 生效）；`<` 输入重定向会按 `Read` 规则检查（**v2.1.257+** 生效）。

### 3. `Read` / `Edit` 路径规则与 4 种锚点

`Read` 和 `Edit` 规则使用 gitignore 风格语法，开头的斜杠数量决定了基准锚点，极易写错：

| 前缀写法 | 含义 | 示例 | 实际匹配范围 |
|---|---|---|---|
| `//path` | 文件系统绝对路径 | `Read(//Users/alice/secrets/**)` | `/Users/alice/secrets/**` |
| `~/path` | 用户主目录路径 | `Read(~/Documents/*.pdf)` | `/Users/alice/Documents/*.pdf` |
| `/path` | **相对于定义该规则的配置文件来源** | `Edit(/src/**/*.ts)` | 项目配置中为 `<主工作目录>/src/**/*.ts`；用户 `~/.claude/settings.json` 中为 `~/.claude/src/**/*.ts` |
| `path` 或 `./path` | 相对于当前工作目录（cwd） | `Read(*.env)` | `<cwd>/*.env`（裸文件名按 gitignore 语义匹配任意深度） |

使用文件规则时必须注意以下 4 条硬性规律：

1. **单斜杠 `/Users/...` 不是绝对路径**：必须写双斜杠 `//Users/...`。在全局 `~/.claude/settings.json` 里写 `Read(/secrets/**)` 只会拦截 `~/.claude/secrets/**`，要在所有项目拦截请用 `Read(.env)` 或 `//` 绝对路径。
2. **单段目录在 `allow` 和 `deny` 中的深度不同**：`Edit(src/**)` 写在 `allow` 中只匹配 `<cwd>/src/**`；但写在 `deny` 或 `ask` 中会匹配当前目录下**任意深度**的 `src` 目录（例如 `vendor/pkg/src/lib.js`）。如需跨规则统一，请显式写 `Edit(/src/**)`（仅顶层）或 `Edit(**/src/**)`（任意深度）。
3. **`.claudeignore` 无效，且没有 `Write(path)` / `Grep(path)` / `Glob(path)`**：项目里的 `.claudeignore` 不起作用，必须迁移为 `Read(...)` 拒绝规则；`Write` / `NotebookEdit` 的路径限制统一写 `Edit(...)`，`Grep` / `Glob` 的路径限制统一写 `Read(...)`。写 `Grep(docs/**)` 不会生效。
4. **`Read` 拒绝规则会连带屏蔽多处上下文**：`Read(path)` 命中后，同时会阻止 `Edit` 与 `Write` 读写该路径（v2.1.228+，但 `NotebookEdit` 需另配 `Edit` 拒绝），并过滤掉 `@file` 提及、终端粘贴的图片路径、目录列表及 IDE 共享的打开文件上下文（v2.1.290+）。

### 4. 其他工具规则与按参数匹配

- **`WebFetch`**：使用 `domain:` 前缀（大小写不敏感，v2.1.172+ 支持通配符），如 `WebFetch(domain:github.com)` 或 `WebFetch(domain:*.example.com)`。注意：`deny: ["WebFetch"]` 会移除工具但不改沙盒网络策略，而 `deny: ["WebFetch(domain:*)"]` 还会同步锁死沙盒出站域名。
- **`MCP`**：整台服务用 `mcp__<server>__*`，单个工具用 `mcp__<server>__<tool>`（服务名中的 `.` 或空格需替换为 `_`）。MCP 工具的 `allow` 规则不能带括号参数。
- **`Agent`（子代理）**：用 `Agent(Explore)`、`Agent(Plan)` 或 `Agent(my-custom-agent)` 控制子代理调用权限。
- **按顶层入参匹配（仅 `deny` / `ask`）**：可用 `Tool(param:value)` 对内置工具的标量顶层参数做拦截，例如：
  - `Agent(model:opus)`：禁止子代理请求 Opus 模型档位
  - `Agent(isolation:worktree)`：禁止或询问创建 worktree 隔离
  - `Bash(run_in_background:true)`：拦截后台运行的 Bash 命令
  - 注意：`Bash(command:...)`、`Read(file_path:...)`、`WebFetch(url:...)` 等主内容字段不支持该语法，会被直接忽略并报启动警告。

---

## 三、可直接复制的实战配置模板

### 1. 项目级团队共享护栏（`.claude/settings.json`）

拦截敏感密钥文件与高危 Git/发布命令，同时放行日常只读与测试脚本（提交至 Git 供团队共享）：

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run test *)",
      "Bash(npm run lint *)",
      "Bash(git status)",
      "Bash(git diff *)"
    ],
    "ask": [
      "Bash(git push *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(!./.env.example)",
      "Read(./secrets/**)",
      "Edit(./.env)",
      "Edit(./.env.*)",
      "Edit(./secrets/**)",
      "Bash(rm -rf *)",
      "Bash(sudo *)"
    ]
  }
}
```

> 说明：上面的 `!./.env.example` 利用 gitignore 否定语法，从同文件前面的 `./.env.*` 规则中豁免模板文件。注意 `!` 否定只能豁免**同一个配置文件**中排在它前面的相对路径规则，不能豁免 `//`、`~/`、`/` 锚定规则或来自其他层级配置文件的 `deny`。

### 2. 个人全局保护（`~/.claude/settings.json`）

固定默认模式为 `default`（或保持 `auto`），并全局保护 SSH 密钥、云凭证与个人 Shell 启动文件：

```json
{
  "permissions": {
    "defaultMode": "default",
    "deny": [
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Read(~/.gnupg/**)",
      "Edit(~/.bashrc)",
      "Edit(~/.zshrc)"
    ]
  }
}
```

### 3. 锁死工作目录读写边界与禁用高危模式（适合高合规要求）

通过新增权限开关，在**所有模式**（包括 `bypassPermissions`）下拒绝读写工作目录之外的文件，并关闭 `bypassPermissions` 与 `auto` 模式：

```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "disableAutoMode": "disable",
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true,
    "denyInsteadOfPrompting": false
  }
}
```

> 提示：如果只是希望无人值守会话遇到需要确认的操作时不要卡死等待、而是直接拒绝并继续运行，可以在当前模式中将 `"denyInsteadOfPrompting"` 设为 `true`（v2.1.314+ 支持 `blockWritesOutsideWorkingDirectories`）。

---

## 四、常见隐形坑与排查命令

### 1. 坑一：`Bash(curl *)` / `Bash(rm *)` 不是硬安全边界

Bash 规则按命令文本前缀匹配，同一程序换一种写法即可绕过 `deny` 规则：

- `Bash(curl *)` 拦不住 `/usr/bin/curl https://...` 或 `sh -c 'curl https://...'`
- `Bash(git push *)` 拦不住 `git -C . push origin main`
- `Read(./.env)` 能拦住 `cat .env`、Grep、Glob 和 `@.env`，但拦不住脚本间接读取（如 `python3 -c "print(open('.env').read())"`）

**正确做法**：需要操作系统级别的硬隔离时，务必开启官方沙盒（`/sandbox` 或配置 `sandbox.enabled: true`）限制文件系统可写目录与网络白名单，并配合 `PreToolUse` Hook 对复杂命令文本做二次校验。

### 2. 坑二：受保护路径无视 `permissions.allow`

`.git`、`.claude`（不含 `.claude/worktrees/`、自动记忆 Markdown 等少数内置目录）、`.vscode`、`.husky`、`.bashrc`、`.zshrc`、`.mcp.json`、`.claude.json` 等属于受保护路径。系统会在评估 `settings.json` 的 `allow` 规则**之前**先拦截这些路径，因此配置 `Edit(.claude/**)` 到 `allow` 中依然不会在 `default` / `acceptEdits` 模式下自动放行。

另外，在 Linux 与 macOS 上以 `root` 或 `sudo` 运行时，Claude Code 会直接拒绝进入 `bypassPermissions` 模式（受识别的沙盒容器除外）；传入 `--restricted`（v2.1.248+）时同样禁用 `bypassPermissions`。

### 3. 坑三：关键路径删除（Critical paths）与 2 分钟倒计时

对根目录 `/`、系统顶层目录（`/usr`、`/etc`）、用户主目录 `~`、当前工作目录及其父目录，或未做空值保护的变量通配路径（如 `rm -rf "$DIR"/*`）、外挂卷路径（如 `/Volumes/<drive>`、`/mnt/<name>`）执行 `rm` / `rmdir` 时：

- 任何 `allow` 规则与 `PreToolUse` Hook 返回的 `"allow"` **均无法自动放行**。
- 在 `auto` 和 `bypassPermissions` 模式下，交互式终端会弹出 **2 分钟倒计时**确认框；超时未确认会自动拒绝该命令，连续 **3 次**超时未确认后本轮会话将直接拒绝所有此类删除；在非终端界面（VS Code 聊天面板、Desktop、`-p`）则直接拒绝。
- **避坑写法**：涉及变量删除时加空值守卫（`rm -rf "${DIR:?}"/*`）或改为字面路径，即可通过静态检查。

### 4. 坑四：Workspace Trust（工作区信任）与 `claude -p` 的安全陷阱

在一个尚未信任的新仓库中：

- **交互模式**：项目 `.claude/settings.json` 中的 `permissions.allow` 与 `additionalDirectories` 会被挂起，直到你在信任弹窗中确认；但 `deny` 与 `ask` 规则**立即生效**。
- **非交互 `claude -p` 与 SDK 模式**：不会弹出信任窗口，未信任目录的 `permissions.allow` 不会生效（stderr 会打印 `this workspace has not been trusted`），**但仓库自带的 Hook、`env`、`apiKeyHelper` 与项目 `.mcp.json` 仍可能被加载运行**。

运行来源不明的第三方仓库前，建议用以下任一安全方式启动：

```bash
# 方式 A：只加载用户级配置，跳过项目级 settings.json 与 .mcp.json
claude -p "总结这个仓库的结构" --setting-sources user

# 方式 B：bare 模式（跳过项目 Hooks、Skills、命令、子代理、插件与 .mcp.json）
claude -p "总结这个仓库的结构" --bare
```

### 5. 坑五：进入 `auto` 模式时宽泛规则会被临时收起

进入 `auto` 模式后，为了防止绕过后台分类器安全检查，Claude Code 会临时忽略宽泛的任意代码执行 `allow` 规则（退出 `auto` 模式时自动恢复），包括：

- `Bash(*)` / `PowerShell(*)`
- 解释器通配规则如 `Bash(python*)`
- 包装器加通配符如 `Bash(timeout *)`
- 通配符开头的命令如 `Bash(* --version)`
- 包管理器 `run` 类宽泛规则、`Agent` 的 `allow` 规则、`Monitor` 的 `allow` 规则

同时，如果 `auto` 模式的分类器**连续拦截 3 次**或**单会话累计拦截 20 次**，会自动暂停 `auto` 模式并回退到人工确认弹窗。使用自定义 API 网关或代理且开启了服务端分类器评审（v2.1.278+ 默认对设置了 `ANTHROPIC_BASE_URL` 的会话启用）时，若网关截断或改写了评审结果导致 `The server returned no safety verdict`，可尝试设置 `CLAUDE_CODE_AUTO_MODE_SERVER=0` 改回客户端分类器请求，或检查网关是否透传了相关请求字段。

### 6. 常用排障命令与会话内指令

```bash
# 1. 检查已加载的配置与被跳过的无效规则（如带括号的 mcp__ 规则）
claude doctor

# 2. 导出 auto 模式分类器内置的默认放行与拦截规则（JSON）
claude auto-mode defaults

# 3. 查看模型调用工具时实际传入的顶层参数名（用于编写 Tool(param:value) 规则）
claude -p "Use a subagent on Opus to list the test files" --output-format stream-json --verbose

# 4. 排查 auto 模式分类器实际使用的模型与拦截原因
claude --permission-mode auto --debug-file /tmp/classifier-debug.log
```

会话内常用快捷命令：

- `/permissions`：实时查看每条规则来自哪个 `settings.json`，以及在 `auto` 模式下查看 **Recently blocked**（近期被拦截）和分类器规则；支持任务进行中动态增删规则并在下一次工具调用立即生效（v2.1.234+）。
- `/sandbox`：开启 OS 级沙盒及沙盒内 Bash 自动放行模式。

---

## 参考资料

以下内容核对于 2026 年 12 月：

- [Configure permissions (Claude Code Docs)](https://code.claude.com/docs/en/permissions)
- [Choose a permission mode (Claude Code Docs)](https://code.claude.com/docs/en/permission-modes)
