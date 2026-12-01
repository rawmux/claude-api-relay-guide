# Claude Code 记忆机制与 CLAUDE.md：分层加载、按路径规则与自动记忆排查

Claude Code 每次启动新会话都会打开一个全新的上下文窗口，跨会话保留项目规范和个人偏好的两套机制是 **CLAUDE.md / AGENTS.md 指令文件** 与 **Auto Memory（自动记忆）**。如果配置位置、加载时机或体积边界没搞清，经常会出现「规则写了却不生效」「子目录规则被截断」「`AGENTS.md` 被静默跳过」或「`/compact` 之后指令丢失」等问题。

本文依据 Claude Code 官方记忆文档（内容与版本号核对于 **2026 年 12 月**），拆解 `CLAUDE.md` 4 层作用域、`.claude/rules/` 按路径规则、`AGENTS.md` 共存策略、Auto Memory 存储机制，以及可直接复制使用的配置模板与排查命令。

---

## 一、CLAUDE.md 与 Auto Memory 的边界

两套机制解决的问题不同，且在 Claude Code 中都属于**上下文信息**，而非硬性权限控制：

| 对比维度 | CLAUDE.md / AGENTS.md | Auto Memory（自动记忆） |
|---|---|---|
| **由谁编写** | 你或团队手工编写 | Claude 根据纠正与偏好自动记录 |
| **存放内容** | 构建命令、代码规范、架构约束、工作流 | 个人习惯、历史纠偏、代码外上下文（`user` / `feedback` / `project` / `reference`） |
| **作用域** | 组织托管、用户级、项目级、项目本地级 | 按 Git 仓库隔离（同一仓库所有 worktree 共享） |
| **启动加载方式** | 完整加载（单文件上限 **4 MiB**；子目录与按路径规则按需加载） | 开启时自动加载 `MEMORY.md` 的前 **200 行或 25KB**（先到为准） |
| **约束力** | 上下文引导（提示词级软约束） | 上下文参考（提示词级软约束） |

> **关键边界**：如果某条规则必须无条件执行（例如禁止读写 `.env`、提交前强制跑 lint），不要只写在 `CLAUDE.md` 里，应配合 `settings.json` 中的 `permissions.deny` 或 `PreToolUse` / `PostToolUse` Hook 从客户端层面强制执行。若需要在系统提示词层追加自动化指令，可使用 CLI 参数 `--append-system-prompt`。

---

## 二、CLAUDE.md 的 4 层作用域与加载顺序

Claude Code 按「从宽泛到具体」的顺序加载 4 个作用域的 `CLAUDE.md`；多份文件会**拼接进上下文**，越晚加载的内容出现在上下文越靠后的位置：

| 加载顺序 | 作用域 | 文件路径 | 适用内容 | 共享范围 |
|---|---|---|---|---|
| 1 | **Managed policy（托管策略）** | macOS：`/Library/Application Support/ClaudeCode/CLAUDE.md`<br>Linux / WSL：`/etc/claude-code/CLAUDE.md`<br>Windows：`C:\Program Files\ClaudeCode\CLAUDE.md` | 公司安全合规、统一编码规范 | 机器上所有用户（IT/DevOps 下发） |
| 2 | **User（用户级）** | `~/.claude/CLAUDE.md` | 个人通用编码风格、工具习惯 | 仅自己（跨所有项目生效） |
| 3 | **Project（项目级）** | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 构建测试命令、项目约定、目录职责 | 提交进 Git，团队共享 |
| 4 | **Local（项目本地级）** | `./CLAUDE.local.md` | 本地沙箱地址、个人测试账号/路径 | 仅自己（需加入 `.gitignore`） |

### 1. 目录树拼接与子目录按需加载

- **向上回溯（启动时加载）**：在 `foo/bar/` 启动 Claude Code 时，会依次加载 `foo/CLAUDE.md`、`foo/CLAUDE.local.md`、`foo/bar/CLAUDE.md`、`foo/bar/CLAUDE.local.md`。同一目录下，`CLAUDE.local.md` 排在 `CLAUDE.md` 之后。
- **向下按需（操作时加载）**：工作目录之下的子目录 `CLAUDE.md` / `CLAUDE.local.md` 不会在启动时加载，只有当 Claude 使用 `Read`、`Edit`、`Write` 或等价单文件读取命令（如 `cat`、`head`）访问该子目录中的文件时，才会加载并提示 `Loaded`。
- **附加目录（`--add-dir`）**：使用 `--add-dir` 挂载额外目录时，默认不加载其中的记忆文件。如需加载，需显式设置环境变量：

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared-config
```

设置该变量后，Claude Code 会加载附加目录下的 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 以及不带 `paths` 的 `.claude/rules/*.md`。若要持久化，可写入 `~/.claude/settings.json` 的 `env` 对象中。

### 2. 组织托管内联配置与 Monorepo 排除

- **在 `managed-settings.json` 中内联**：管理员也可直接在托管配置中通过 `claudeMd` 字段下发指令（仅在 managed/policy 层生效，写入用户或项目 `settings.json` 无效）：

```json
{
  "claudeMd": "Always run `make lint` before committing.\nNever push directly to main."
}
```

- **Monorepo 屏蔽无关上级规则**：在大仓库中，可在本地 `.claude/settings.local.json` 中用 `claudeMdExcludes` 按绝对路径 glob 屏蔽其他团队或顶层文件（托管策略无法被排除；各层配置的数组会自动合并）：

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

### 3. `@path` 导入语法与体积控制

`CLAUDE.md` 支持用 `@path/to/import` 导入其他 Markdown 或配置文件（相对路径以包含该导入语句的文件为准，最大递归深度 **4 层**）：

```markdown
项目概览见 @README，常用脚本见 @package.json。

# 补充规范
- Git 提交规范 @docs/git-instructions.md
- 含空格路径用反斜杠转义 @Design\ Docs/api-conventions.md
```

使用导入语法时注意 4 个细节：

1. **避免误触发**：用反引号包裹（如 `` `@README` ``）或放进围栏代码块中的 `@` 会保留字面量，不会触发导入；路径不要加双引号，否则整个导入会被跳过。
2. **外部导入审批**：如果项目级 `CLAUDE.md` 导入了工作目录之外的文件（例如 `@~/.claude/my-project-instructions.md` 用来在多个 git worktree 之间共享个人指令），首次加载会弹出审批对话框，拒绝后该外部导入将永久禁用且不再提示。
3. **HTML 注释不占上下文**：块级注释 `<!-- maintainer notes -->` 会在注入上下文前自动剥离（代码块内除外），适合写给人看的维护备注。
4. **控制行数与字符数**：单个 `CLAUDE.md` 建议控制在 **200 行以内**；单文件超过 **4 MiB** 会被直接跳过。注意 `@path` 导入只是模块化组织写法，**不会减少启动上下文占用**（所有导入内容会在启动时一并展开）。

---

## 三、用 `.claude/rules/` 拆分规则与按路径加载

当项目规范变多时，把细碎规则放进 `.claude/rules/`（支持任意深度子目录），或放在用户级 `~/.claude/rules/`（用户级规则先于项目级规则加载）：

```text
your-project/
├── .claude/
│   ├── CLAUDE.md
│   └── rules/
│       ├── code-style.md
│       └── backend/
│           └── api-design.md
```

### 1. `paths` 条件加载（节省上下文的关键）

在规则文件顶部添加 YAML frontmatter 的 `paths` 字段，使该规则仅在 Claude 读写或用单文件命令读取匹配文件时才注入上下文：

```markdown
---
paths:
  - "src/api/**/*.{ts,tsx}"
  - "tests/**/*.test.ts"
---

# API 开发规范

- 所有接口入参必须经过 schema 校验
- 统一使用标准错误响应结构，禁止直接暴露堆栈
```

`paths` 使用要点：

- **支持字段**：`paths` 是规则 frontmatter 中唯一会被读取的字段，其他字段会被静默忽略；加载进上下文前 frontmatter 会被剥离。若 YAML 语法错误，整段 frontmatter 会被忽略，规则退化为启动时无条件加载（可用 `claude --debug` 查看解析错误）。
- **基准目录**：项目规则相对 `.claude` 所在目录解析；`~/.claude/rules/` 中的用户级规则相对当前会话的主工作目录解析。
- **花括号展开预算**：同一规则文件中的 `paths` 共享 **1,000 个展开模式与 4 MiB** 的预算（不含花括号的模式不计入预算）；超出预算时，含花括号的模式将按字面量处理而不展开。文件名包含字面量 `[` 时需在单引号中转义，例如 `'photos \[2024/**'`。
- **符号链接共享**：`.claude/rules/` 支持符号链接跨项目共享规则目录或单文件；指向工作目录外部的符号链接首次会触发外部导入审批，且审批后**仅无 `paths` 的规则**会生效；网络路径（`\\server\share`、`/net`、`/Network`）不会被跟随。在 Claude Code v2.1.239+ 中，`claudeMdExcludes` 既可匹配 `.claude/rules/` 下的链接路径，也可匹配其目标真实路径。

### 2. 按需加载文件的字符截断上限（v2.1.309+）

从 Claude Code **v2.1.309** 起，所有「按需加载」的指令文件（子目录 `CLAUDE.md` / `CLAUDE.local.md` 及其 `@path` 导入、子目录 `.claude/rules/`、以及带 `paths` 的规则文件）都受单文件字符上限约束：

| 会话上下文窗口 | 按需单文件字符上限 | 超限行为 |
|---|---|---|
| **200K 上下文窗口** | **40,000** 字符 | 仅注入文件开头，末尾提示 Claude 用 Read 工具读取剩余部分 |
| **1M 上下文窗口**（Opus 4.6 / Sonnet 4.6） | **200,000** 字符 | 同上 |
| **1M 上下文窗口**（后续更新模型） | **150,000** 字符 | 同上 |

可用以下命令检查规则或子目录指令文件的字符数是否越界：

```bash
wc -m .claude/rules/api-design.md path/to/subdir/CLAUDE.md
```

---

## 四、AGENTS.md 兼容与共存配置（v2.1.277+）

从 Claude Code **v2.1.277** 起，如果仓库已经为其他编码工具维护了 `AGENTS.md`，Claude Code 可以直接读取（`AGENTS.local.md`、`AGENTS.override.md` 及 `.agents/` 目录下文件不会被自动读取）。

### 1. 默认行为与避坑

默认模式为 `claude-md-or-agents-md`：

- 只有当工作目录及其所有上级目录中**不存在** `./CLAUDE.md`、`./.claude/CLAUDE.md` 或 `./CLAUDE.local.md` 时，Claude Code 才会在启动时加载沿途的 `AGENTS.md` / `.claude/AGENTS.md`，并在子目录按需读取子目录 `AGENTS.md`。
- 注意：`~/.claude/CLAUDE.md`、托管 `CLAUDE.md` 和 `.claude/rules/` 不影响 `AGENTS.md` 的读取；但一旦你在项目里新建了 `./CLAUDE.local.md`，默认模式就会停止自动读取 `AGENTS.md`。

### 2. 同时加载 CLAUDE.md 与 AGENTS.md

如果需要保留 `CLAUDE.md` / `CLAUDE.local.md` 同时读取 `AGENTS.md`，有两种配置方法：

**方法 A（推荐）：修改 Project instructions 设置**

在会话中执行 `/config` 将 **Project instructions** 设为 `claude-md-and-agents-md`，或在用户级 `~/.claude/settings.json` 中配置（注意：该设置写在项目级或本地级 `settings.json` 中会被忽略；v2.1.285 之前内置插件 ID 为 `agents-md@builtin`，v2.1.285+ 同时兼容新旧 ID）：

```json
{
  "pluginConfigs": {
    "cc-plugin-agents-md@builtin": {
      "options": {
        "instructionFiles": "claude-md-and-agents-md"
      }
    }
  }
}
```

`instructionFiles` 可选值共有 4 个：`claude-md-or-agents-md`（默认）、`claude-md-and-agents-md`（先读同目录 `CLAUDE.md` 再读 `AGENTS.md`）、`claude-md`（仅 `CLAUDE.md`）、`managed-only`（启动时仅加载托管 `CLAUDE.md` 与 Auto Memory，排除用户/项目/本地 `CLAUDE.md` 与 `AGENTS.md`）。

**方法 B：用 `@AGENTS.md` 导入（兼容老版本或跨平台）**

在低于 v2.1.277 的版本、或通过 `/plugin` 禁用了内置插件的环境中，在 `./CLAUDE.md` 第一行写 `@AGENTS.md` 即可（Windows 团队不要用 `ln -s AGENTS.md CLAUDE.md`，Git 默认会把符号链接检出为单行文本）。即使以后升级到支持直接读取 `AGENTS.md` 的版本，保留 `@AGENTS.md` 也不会导致重复加载两次。

---

## 五、Auto Memory 自动记忆配置与清理

开启 Auto Memory 后，Claude 会在交互过程中把可复用的事实写进本机目录，并在索引文件 `MEMORY.md` 中维护目录：

```text
~/.claude/projects/<project>/memory/
├── MEMORY.md            # 索引文件，每次启动加载前 200 行或 25KB
├── user_role.md         # user 类记忆（按需读取）
├── feedback_testing.md  # feedback 类记忆（按需读取）
└── ...
```

- **默认开关**：本地交互式终端默认开启；自托管环境默认关闭。可在会话中输入 `/memory` 开关，或在项目 `.claude/settings.json` 中关闭单个项目的自动记忆：

```json
{
  "autoMemoryEnabled": false
}
```

也可以通过环境变量全局关闭：

```bash
export CLAUDE_CODE_DISABLE_AUTO_MEMORY=1
```

- **自定义存储目录**：在 `settings.json` 中配置 `autoMemoryDirectory`（必须为绝对路径或 `~/` 开头；若写在项目级配置文件中受工作区信任规则限制，且开启 `permissions.blockReadsOutsideWorkingDirectories` 时不生效）：

```json
{
  "autoMemoryDirectory": "~/my-custom-memory-dir"
}
```

- **不会被 `cleanupPeriodDays` 清理**：定期会话记录清理会跳过 `memory/` 目录，所有自动记忆均为纯 Markdown 文件，随时可以通过 `/memory` 打开查看、修改或删除。

---

## 六、常用初始化与排障命令速查

| 症状 | 排查步骤与对应命令 |
|---|---|
| **从零生成项目 `CLAUDE.md`** | 在项目根目录运行 `/init`（会读取 `.cursor/rules/`、`.github/copilot-instructions.md`）；设置 `CLAUDE_CODE_NEW_INIT=1` 可启用多阶段交互向导。迁移其他工具全套配置用 `/import` |
| **怀疑 `CLAUDE.md` 没加载** | 运行 `/context all`（全屏模式下单敲 `/context` 会折叠列表），检查 **Memory files** 清单；或运行 `/memory` 打开对应文件核对路径 |
| **规则过时或互相打架** | 运行 `/doctor prompt-audit`（v2.1.283+），自动扫描 `CLAUDE.md`、`AGENTS.md`、`.claude/rules/`、skills 等并列出过期模型名、失效路径与冲突条款（只出报告不擅自改文件） |
| **规则太长被建议精简** | 运行 `/doctor` 获取精简建议，剔除代码库本身可推导的目录树和依赖列表，只保留非默认约定与常见坑 |
| **调试子目录或 `paths` 规则触发时机** | 配置 `InstructionsLoaded` Hook 记录每次加载的文件路径与触发原因；用 `wc -m` 确认未超出按需文件字符上限 |
| **`AGENTS.md` 没生效** | 确认 `claude --version` 为 v2.1.277+（旧版本升级至 v2.1.281+ 以修复部分后端不生效问题）；检查目录及上级是否有 `CLAUDE.md` 或 `CLAUDE.local.md`；用 `/memory` 核对列表中是否出现 `AGENTS.md` |
| **执行 `/compact` 后规则忘了** | 项目根 `CLAUDE.md` 会在压缩后从磁盘重新加载；会话中口头叮嘱的规则不会保留，需写进 `CLAUDE.md` 或让 Claude 存入 Auto Memory；子目录与 `paths` 规则会在再次读写对应文件时按需重载 |
| **Git 提交规则被内置提示词覆盖** | 在 `settings.json` 中将 `includeGitInstructions` 设为 `false`，并按需通过 `attribution` 配置提交署名 |

---

## 参考资料

以下内容核对于 2026 年 12 月：

- [How Claude remembers your project (Claude Code Docs)](https://code.claude.com/docs/en/memory)
- [Debug your configuration (Claude Code Docs)](https://code.claude.com/docs/en/debug-your-config)
- [Claude Code Settings Reference](https://code.claude.com/docs/en/settings-reference)
- [Claude Code Hooks Reference (`InstructionsLoaded`)](https://code.claude.com/docs/en/hooks)
