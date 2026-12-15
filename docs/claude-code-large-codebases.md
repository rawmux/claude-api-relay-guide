# Claude Code 大型代码库与 Monorepo 实战指南：目录隔离、稀疏 Worktree 与 LSP 代码智能

在包含几十个包的 Monorepo 或百万行级的单仓项目中，直接沿用小项目的默认用法往往会遇到两个问题：一是根目录 `CLAUDE.md` 越写越长，每次对话都把无关子系统的规范塞进上下文；二是 Claude 为定位符号或阅读依赖反复扫描整棵目录树，消耗大量输入 token 并拖慢响应。

本文依据 Claude Code 官方文档编写（参数名、配置结构与插件清单核对于 **2026 年 12 月**），整理在 Monorepo 与大型代码库中控制上下文范围、减少无效读盘、加速稀疏 Worktree 与接入 LSP 代码智能的完整配置方案。

---

## 一、先定启动位置与能力分层

启动 `claude` 时所在的当前工作目录（CWD），会直接决定文件读写边界、启动时自动加载的 `CLAUDE.md` 范围以及生效的项目级配置文件。

| 启动位置 | 默认文件访问范围 | 启动时加载的 `CLAUDE.md` | 适用场景 |
|---|---|---|---|
| 仓库根目录 | 仓库内全部文件 | 仅根目录；子目录文件按需加载 | 跨多个包或子系统的联动改动 |
| 某个子目录（如 `packages/api/`） | 仅该子树，除非显式授权其他目录 | 当前目录及其所有父级目录直至仓库根 | 聚焦单个服务、包或模块的开发 |

> [!IMPORTANT]
> **项目设置不会沿目录树向上继承**：与 `CLAUDE.md` 不同，`.claude/settings.json` 只按当前启动位置读取对应目录的配置，不会自动合并父目录的项目设置。如果你习惯从子目录启动，该子目录的 `.claude/settings.json` 必须自包含。

本文涉及的 8 项配置彼此独立、可按需叠加：

| 目标 | 对应配置 / 机制 | 常见存放位置 |
|---|---|---|
| 按模块加载规范，避免单文件膨胀 | 分层 `CLAUDE.md` 或 `.claude/rules/` | 提交进仓库 |
| 彻底跳过无关团队或遗留包的规范 | `claudeMdExcludes` | `.claude/settings.local.json` 或团队配置 |
| 禁止读取构建产物、生成代码与 vendored 依赖 | `permissions.deny` 中的 `Read` 规则 | `.claude/settings.json` / 本地 / 托管配置 |
| 用语言服务器跳转定义与实时报错，替代全文搜 | Code Intelligence（LSP）插件 | 用户安装 + `enabledPlugins` |
| Worktree 只检出当前任务需要的目录 | `worktree.sparsePaths` + `symlinkDirectories` | `.claude/settings.json` |
| 从子目录启动时访问兄弟包或外部仓库 | `permissions.additionalDirectories` 或 `--add-dir` | 项目配置或命令行参数 |
| 为特定包提供按需触发的操作流程 | 子目录 `.claude/skills/` 或 `paths` 规则 | 提交进仓库 |
| 分层维护失效时统一治理跨仓规范 | 内部 Plugin Marketplace + MCP 检索服务 | 平台团队托管分发 |

下文示例统一以如下 Monorepo 结构为例（单仓大型项目可替换为 `src/backend/`、`src/db/` 等子系统目录）：

```text
monorepo/
  CLAUDE.md                     # 仓库级通用规范
  packages/
    api/
      CLAUDE.md                 # API 包专属规范
      .claude/skills/
      src/
    web/
      CLAUDE.md                 # 前端包专属规范
      .claude/skills/
      src/
    shared/
      CLAUDE.md                 # 公共库规范
      src/
```

---

## 二、指令分层与静态排除

### 1. 两层 `CLAUDE.md` 拆分

在大型仓库中，推荐采用「根目录通用规则 + 子目录专属规则」的两层结构并提交到 Git，由各目录负责人随代码变更在 PR 中同步维护：

根目录 `CLAUDE.md` 只放全仓一致的规则：

```markdown
Run package scripts from the package directory, not the monorepo root.
Prefix commit subjects with the package name, for example `api: add rate limiting`.
Never edit files under packages/*/generated/. Run `npm run codegen` in the package instead.
```

子目录 `packages/api/CLAUDE.md` 只写该包技术栈的约束：

```markdown
Copy `.env.example` to `.env` before running anything. Tests and the dev server fail without it.
Write database queries with the Knex query builder. Never put raw SQL strings in route handlers.
Never edit a migration after it has merged. Add a new migration instead.
```

从 `packages/api/` 启动时，Claude Code 会同时加载根目录 `CLAUDE.md` 和 `packages/api/CLAUDE.md`，而不会加载 `packages/web/CLAUDE.md`。验证当前会话实际加载了哪些记忆文件，可在会话中执行：

```text
/context all
```

在输出结果的 **Memory files** 列表下核对；如果已有 `CLAUDE.md` 过于臃肿，可执行 `/doctor` 做体检精简。关于多层记忆的详细加载规则，参见 [Claude Code 记忆机制与 CLAUDE.md 指南](claude-code-memory.md)。

### 2. 子目录 `CLAUDE.md` 与 `.claude/rules/` 怎么选

两者都能把指令限定在代码树的一部分，区别在于维护方式与加载时机：

| 方案 | 存放位置 | 加载时机 | 适用场景 |
|---|---|---|---|
| 子目录 `CLAUDE.md` | 与代码同目录 | 从该目录启动时立即加载，或从根目录访问到该目录时按需加载 | 各模块独立负责规范，随业务代码一起评审版本 |
| `.claude/rules/` 路径规则 | 仓库根目录 `.claude/rules/` | Claude 处理匹配 `paths:` glob 的文件时加载 | 集中管理规范，或同一条规则作用于分散的多处路径 |

### 3. 用 `claudeMdExcludes` 屏蔽永不涉及的包

从仓库根目录启动会话时，Claude 访问到某个子目录就会按需加载其 `CLAUDE.md`。对于其他团队维护的包、遗留目录或第三方源码子树，可用 `claudeMdExcludes` 永久跳过。

如果仅对自己生效，写入 `.claude/settings.local.json`（手动新建时记得加入 `.gitignore`）。注意：**匹配对象是文件的绝对路径**，写相对风格规则时要以 `**/` 开头：

```json
{
  "claudeMdExcludes": [
    "**/packages/web/**",
    "**/packages/legacy-*/**",
    "/home/user/monorepo/vendor-fork/CLAUDE.md"
  ]
}
```

常见写法说明：

- `"**/packages/web/**"`：跳过 `packages/web/` 下所有 `CLAUDE.md` 与规则文件；
- `"**/packages/*/CLAUDE.md"`：跳过所有子包的 `CLAUDE.md`，仅保留仓库根目录文件；
- `claudeMdExcludes` 支持在 user / project / local / managed 任意作用域配置，且多作用域数组会**自动合并**；
- 组织通过托管配置下发的 managed `CLAUDE.md` 无法被任意作用域的 `claudeMdExcludes` 排除；
- 该配置适合静态长期屏蔽；若只是今天改 A 包、明天改 B 包，直接切换启动目录更灵活。

### 4. 保持规范不过时的三个做法

- **随 PR 同步评审**：把 `CLAUDE.md` 变更当作普通文档变更随代码一起审查；
- **大版本模型升级后清理**：旧模型时代用来绕过能力短板的指令（例如强行要求单文件重构），在新模型已能原生处理后应及时删去，减少上下文开销；
- **配合 `Stop` Hook 自动复盘**：`Stop` Hook 在每轮回复结束时会收到会话 transcript 路径，可写脚本在会话踩坑后趁上下文清晰直接提议补充 `CLAUDE.md` 条目（配置方式见 [Claude Code Hooks 实战指南](claude-code-hooks.md)）。

---

## 三、减少无效文件读取：`Read` 拒绝规则与 LSP 代码智能

### 1. 用 `permissions.deny` 拦截生成代码与 vendored 依赖

Claude Code 的内置搜索默认遵守 `.gitignore`，因此已被忽略的 `node_modules/`、`dist/`、`build/` 不会出现在搜索结果里。但很多大型仓库会把生成的协议代码（protobuf / OpenAPI 客户端）或 vendored SDK 提交进 Git，此时需要配置 `Read` 拒绝规则：

```json
{
  "permissions": {
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)",
      "Read(./**/*.generated.*)",
      "Read(./**/vendor/**/*)"
    ]
  }
}
```

配置时有四个关键细节容易踩坑：

1. **目录规则结尾用 `/**/*` 而非 `/**`**：`/**/*` 只阻止读取目录内部的文件，保留对目录本身的访问，这样 Claude 依然可以执行 `ls dist` 或 `cd build`。
2. **配置文件作用域与路径锚点**：
   - 全团队生效：提交到 `.claude/settings.json`（从根目录启动就放根目录，从子目录启动则放各自子目录的 `.claude/`）；
   - 仅个人生效：放在仓库根目录的 `.claude/settings.local.json`，在仓库内任意目录启动的 CLI 会话都会读取该文件（Windows 等不以仓库根为准的场景除外）。但**相对路径规则（如 `Read(./**/vendor/**/*)`）依然以当前启动目录为锚点**；如果你经常从子目录启动，个人规则应写成双斜杠开头的绝对路径，例如 `Read(//absolute/path/to/repo/**/vendor/**/*)`；
   - 全员强制生效：放入组织级 managed settings，用户与项目配置均无法覆盖。
3. **生效边界**：`Read` 拒绝规则覆盖内置文件工具，以及 Bash 中可识别的文件命令参数（如 `cat`、`head`）和输入重定向（如 `< file`）。内置 `Grep` 和 `Glob` 会尽力过滤被拒绝路径。
4. **Bash 盲区**：直接在 Bash 中运行 `grep -r` 或 `find` 扫描包含被拒文件的目录时，输出仍可能带出被拒文件内容。完整规则语法见 [Claude Code 权限模式与细粒度规则指南](claude-code-permissions.md)。

### 2. 用 Code Intelligence（LSP）插件替代暴力搜文件

在大型代码库里，单靠文本检索定位函数定义或所有调用方会触发大量文件读取和 `Grep` 调用。安装官方 Code Intelligence 插件后，Claude Code 通过 Language Server Protocol（LSP）直连本地语言服务器，获得两项能力：

- **编辑后实时诊断**：每次修改或写入目标语言文件后，语言服务器立即返回类型错误、缺失导入与语法告警，终端显示摘要 `Found N new diagnostic issues in M files (ctrl+o to expand)`，无需每次跑完整编译即可让 Claude 自修（按 **Ctrl+O** 可展开查看详细诊断）；
- **符号级代码导航**：提供只读的 `LSP` 工具按符号跳转定义和查引用，避免大范围读盘扫描。

截至 2026 年 12 月，官方插件市场（`claude-plugins-official`）收录的常见语言插件与依赖二进制如下：

| 语言 | 官方插件名 | 需预先安装的本地二进制 |
|---|---|---|
| TypeScript / JavaScript | `typescript-lsp` | `typescript-language-server`（npm 安装） |
| Python | `pyright-lsp` | `pyright-langserver`（来自 `pyright` 包） |
| Go | `gopls-lsp` | `gopls`（`go install` 安装） |
| Rust | `rust-analyzer-lsp` | `rust-analyzer`（rustup 组件） |
| Java | `jdtls-lsp` | `jdtls`（Eclipse JDT.LS） |
| C / C++ | `clangd-lsp` | `clangd` |
| C# | `csharp-lsp` | `csharp-ls`（.NET 工具） |
| PHP | `php-lsp` | `intelephense`（npm 安装） |
| Ruby | `ruby-lsp` | `ruby-lsp`（Ruby gem） |
| Kotlin | `kotlin-lsp` | `kotlin-lsp`（JetBrains Homebrew tap） |
| Swift | `swift-lsp` | `sourcekit-lsp`（随 Swift 工具链附带） |
| Lua | `lua-lsp` | `lua-language-server` |
| Liquid（Shopify 维护） | `liquid-lsp` | `shopify`（Shopify CLI） |

安装与验证三步（以 TypeScript 为例）：

```bash
# 1. 先安装语言服务器二进制并确认在启动 claude 的 Shell PATH 中可见
npm install -g typescript-language-server typescript
which typescript-language-server
```

```text
# 2. 在 claude 交互会话中安装官方插件
/plugin install typescript-lsp@claude-plugins-official
```

```text
# 3. 验证启动：让 Claude 故意在某个 .ts 文件写入一个类型错误再修复
# 若编辑下方出现 "Found N new diagnostic issues in M files (ctrl+o to expand)" 即生效
# 若未出现，运行 /plugin 切到 Errors 标签页查看是否报 Executable not found in $PATH
```

常见安装报错处理：

- 报 `Marketplace "claude-plugins-official" not found`：先执行 `/plugin marketplace add anthropics/claude-plugins-official`，再重试安装；
- 报 `Plugin "<name>" not found in marketplace "claude-plugins-official"`：本地市场目录过期，先执行 `/plugin marketplace update claude-plugins-official` 后重试；
- 内网无法直连 GitHub 市场：将市场配置为内部 Git 地址或本地路径。

团队启用方式与限制：

- 可在项目 `.claude/settings.json` 中通过 `enabledPlugins` 为团队声明启用，但每位开发者本机仍需各自安装插件及对应的语言服务器二进制；
- 语言服务器在首次编辑匹配后缀的文件时按需启动；**云端会话（cloud sessions）不会启动插件语言服务器**，仅终端会话生效；
- 如果本机 `PATH` 中已存在语言服务器二进制但未装插件，Claude Code 首次编辑对应文件时会弹出 **LSP plugin recommendation** 提示（30 秒未操作视为忽略，累计忽略 5 次或选禁用后不再提示）。如需重新开启，删除 `~/.claude.json` 中的 `lspRecommendationDisabled` 与 `lspRecommendationIgnoredCount`（或从 `lspRecommendationNeverPlugins` 移除对应条目）。
- 官方列表中没有的语言，可通过包含 `.lsp.json` 的自定义插件并用 `--plugin-dir` 加载。

---

## 四、稀疏 Worktree 与跨包目录授权

### 1. 用 `worktree.sparsePaths` 和 `symlinkDirectories` 加速隔离开发

使用 `claude --worktree` 或子代理 `isolation: worktree` 时，默认会检出整个仓库。在大型 Monorepo 中，这会导致创建慢、磁盘占用翻倍。在 `.claude/settings.json` 中配置 `sparsePaths`（基于 git sparse-checkout）和 `symlinkDirectories`，只检出当前需要的目录，并把 `node_modules` 等大目录软链回主仓：

```json
{
  "worktree": {
    "sparsePaths": [
      ".claude",
      "packages/api",
      "packages/shared"
    ],
    "symlinkDirectories": [
      "node_modules"
    ]
  }
}
```

配置规则与隐藏细节：

- **只填目录，不填单个文件**：路径相对于仓库根目录；仓库根目录下的文件（如 `package.json`、`tsconfig.base.json`、lock 文件）始终会自动检出；
- **根目录下的子目录不会自动检出**：因此务必显式把 `.claude` 加入 `sparsePaths`，否则 Worktree 里拿不到仓库根的 `.claude/settings.json` 和 `.claude/rules/`；
- **多作用域合并**：团队公共路径提交到 `.claude/settings.json`，个人追加路径放 `.claude/settings.local.json`（本地可追加，但不能删减已提交路径）；
- **子代理共用同一份列表**：同一会话中所有并行子代理的 Worktree 共享 `sparsePaths`，如果子代理 A 改 `packages/api/`、子代理 B 改 `packages/web/`，两者都要列进去；
- **Git 配置说明**：存在稀疏 Worktree 期间，Git 会在共享 `.git/config` 中启用 `extensions.worktreeConfig`；如果是 Claude Code 自动添加的，最后一个 Worktree 清理完毕后会自动移除；
- **关键坑点（Worktree 启动后的目录切换）**：`sparsePaths` 和 `symlinkDirectories` 是在创建 Worktree 之前从你的启动目录读取的；一旦 Worktree 创建完成，**会话的工作目录会变成 Worktree 根目录**，之后生效的权限规则和 Hooks 来自仓库根 `.claude/settings.json`，而不会继续读原启动子目录的配置。更多 Worktree 机制见 [Claude Code 并行会话与 Git Worktree 隔离实战指南](claude-code-worktrees.md)。

### 2. 跨包与跨仓库授权：`additionalDirectories` vs `--add-dir`

从 `packages/api/` 启动时，默认只能读写该子目录。如果需要同步修改共享类型包 `packages/shared/` 或另一个独立仓库，有两种授权方式：

方式 A：写入配置（适合团队长期固定依赖）

```json
{
  "permissions": {
    "additionalDirectories": [
      "../shared",
      "../web"
    ]
  }
}
```

方式 B：启动时临时传入命令行参数（或会话内使用 `/add-dir`）

```bash
claude --add-dir ../shared
```

两种方式都能授权读写目标目录的文件，但在**是否加载目标目录的 `CLAUDE.md`、`.claude/rules/` 和 Skills** 上存在本质区别：

| 授权方式 | 是否加载目标目录的 `CLAUDE.md` 与 rules | 是否加载目标目录的 Skills |
|---|---|---|
| `permissions.additionalDirectories` 配置 | 从不加载 | 从不加载 |
| `--add-dir` 参数或 `/add-dir` 命令 | 仅设置环境变量后加载 | 加载 |

需要从 `--add-dir` / `/add-dir` 挂载目录一并加载 `CLAUDE.md` 与规则时，启动前加环境变量：

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared
```

> [!WARNING]
> `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` **对 `permissions.additionalDirectories` 无效**。如果你既想把依赖目录写进配置、又希望加载对方的指令文件，应改用 `--add-dir` 或在根目录通过 `.claude/rules/` 统一管理。

---

## 五、按目录拆分 Skills 与大规模治理

### 1. 子目录 Skills 与 `paths` 按文件作用域触发

除了根目录 `.claude/skills/`，每个子包都可以在内部维护专属 Skills，随业务代码一起提交，仅在任务相关时按需展开全文：

```bash
mkdir -p packages/api/.claude/skills/api-testing
```

示例 `packages/api/.claude/skills/api-testing/SKILL.md`：

```markdown
---
name: api-testing
description: Testing patterns for the API package. Use when writing or modifying tests in packages/api/.
---

## Test structure
Tests are in `src/__tests__/` mirroring the `src/` directory structure.
Each route file has a corresponding `.test.ts` file.

## Running tests
- All tests: `npm test`
- Single file: `npm test -- src/__tests__/routes/users.test.ts`
- Watch mode: `npm test -- --watch`

## Patterns
- Use `supertest` for HTTP assertions, not raw fetch
- Always wrap database tests in a transaction that rolls back
- Mock external services in `src/__tests__/mocks/`
```

如果某项技能放在仓库根目录 `.claude/skills/`，但只想在特定路径下自动启用（例如数据库迁移规范），可在 Frontmatter 中使用 `paths` 字段按 glob 限定作用域（如 `**/migrations/**`）。

### 2. 防止 Skill 过多导致描述被截断

Claude 在选择 Skill 时，会先扫描当前作用域内所有已发现 Skill 的 `name` 和 `description`，命中后再加载正文。启动位置不同，进入候选池的 Skill 范围不同：

- **从子目录（如 `packages/api/`）启动**：仅加载当前目录、各父目录直至仓库根，以及用户/企业级 Skills；
- **从仓库根目录启动**：加载根 Skills，且会话中每触达一个新子目录就会把该目录的 Skills 加入候选池，大型仓库下容易累积到数百个；
- **通过 `--add-dir` 挂载兄弟目录**：会一并加载兄弟目录的 Skills（`additionalDirectories` 配置不会）。

当候选 Skill 数量过多时，所有 Skill 名称仍会保留，但**部分 Skill 的 `description` 会被截断甚至丢失**，导致 Claude 失去触发关键词。应对原则：

- 把高频触发词放在 `description` 最前面，保持简短直白（例如 `Testing patterns for the API package. Use when writing or modifying tests in packages/api/.`）；
- 跨多个目录复用的流程（如 PR 规范、发布清单）放回仓库根 `.claude/skills/`；
- 跨仓库共享且需要独立版本迭代的规范，改打包成 Plugin，利用 `plugin-name:skill-name` 命名空间避免与子目录 Skill 冲突。

### 3. 用 OpenTelemetry 审计闲置 Skill

团队想清理长期无人触发的僵尸 Skill，可启用 OpenTelemetry 日志导出并开启工具详情记录：

```bash
export OTEL_LOG_TOOL_DETAILS=1
```

开启后，Skill 名称会按原样写入日志而不脱敏，在 `skill_activated` 事件中查看 `skill.name` 和 `invocation_trigger`（区分由命令、Claude 自动触发还是嵌套 Skill 调用），据此合并或下线低频 Skill。

### 4. 分层 `CLAUDE.md` 难以维护时的演进路径

当子目录 `CLAUDE.md` 数量失控、内容漂移且无人认领根目录时，建议由平台或效能团队把常驻说明迁移到按需加载的机制中：

- **参考手册迁入 Skills**：只在相关任务触发时读取；
- **团队基线打包为 Plugins**：统一维护版本，通过托管配置为全员预装；
- **代码搜索接入 MCP**：如果公司已有代码检索或 RAG 索引服务，封装成 MCP 工具供 Claude 直接查询，替代逐文件读盘；
- **配合 `SessionStart` Hook 按目录推荐插件**：利用 `SessionStart` Hook 向 `stdout` 输出的纯文本会注入首轮上下文的特性，根据输入 JSON 中的启动目录查询仓库内的「路径 → 插件」映射表，在对话第一轮自动提醒新人安装该模块对应的插件。

---

## 六、完整 Monorepo 组合模板与跨包改动建议

### 1. 组合配置模板

如果团队平时从 `packages/api/` 启动日常开发，同时希望在触发 `--worktree` 时依旧生效核心 `Read` 拒绝规则，需要维护两处配置文件：

子目录 `packages/api/.claude/settings.json`（自包含，管日常子目录开发与 Worktree 创建参数）：

```json
{
  "worktree": {
    "sparsePaths": [
      ".claude",
      "packages/api",
      "packages/shared"
    ],
    "symlinkDirectories": [
      "node_modules"
    ]
  },
  "permissions": {
    "additionalDirectories": [
      "../shared"
    ],
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)"
    ]
  }
}
```

仓库根目录 `.claude/settings.json`（管 Worktree 启动后的会话工作目录）：

```json
{
  "permissions": {
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)"
    ]
  }
}
```

落地后的仓库目录结构：

```text
monorepo/
  CLAUDE.md
  .claude/settings.json                           # Worktree 会话生效的拒绝规则
  packages/
    api/
      CLAUDE.md
      .claude/settings.json                       # sparsePaths、additionalDirectories、拒绝规则
      .claude/skills/api-testing/SKILL.md
    web/
      CLAUDE.md
      .claude/skills/component-patterns/SKILL.md
    shared/
      CLAUDE.md
```

从 `packages/api/` 启动后的实际效果：

1. 自动加载根目录 `CLAUDE.md` 与 `packages/api/CLAUDE.md`，不加载 `packages/web/CLAUDE.md`；
2. 可直接读写 `packages/api/` 与 `packages/shared/`；
3. 跳过读取 `dist/` 和 `build/` 下的构建产物；
4. 按需发现 `api-testing` Skill；
5. 创建 Worktree 时仅检出 `.claude/`、`packages/api/`、`packages/shared/` 及根目录文件，软链复用 `node_modules`，且根目录的拒绝规则在 Worktree 中持续生效。

### 2. 跨包改动的两条会话技巧

- **共享定义与调用方放进同一会话**：例如修改 `packages/shared/` 里的类型并同步改 `api` 和 `web` 的调用方，在同一个会话里一次交待清楚，避免拆成多个会话后各包推导出的设计不一致；
- **先切 Plan Mode 落盘计划再动代码**：跨包任务容易触发上下文压缩（compaction），在 Plan Mode 下生成的计划文件会在每次压缩后由 Claude Code 自动重新注入，避免长对话中途丢失全局改造方案。

---

## 七、常见排查与避坑清单

1. **从子目录启动后，根目录 `.claude/settings.json` 里的规则全没生效**
   - `.claude/settings.json` 不会从父目录继承。子目录启动必须在该子目录下维护自包含的 `.claude/settings.json`，或把全员强制项移到托管配置。
2. **创建 Worktree 后，原本子目录配的 `permissions.deny` 或 Hooks 失效了**
   - Worktree 创建后会话工作目录切换到 Worktree 根目录，转而读取仓库根目录的 `.claude/settings.json`。确保 `.claude` 已写入 `sparsePaths`，并在仓库根 `.claude/settings.json` 中同步放入需要在 Worktree 内生效的权限与 Hooks。
3. **配了 `additionalDirectories` 和 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`，但兄弟包的 `CLAUDE.md` 还是没加载**
   - 该环境变量只对命令行 `--add-dir` 或会话内 `/add-dir` 生效，对配置文件里的 `permissions.additionalDirectories` 无效。
4. **把 `Read(./**/vendor/**/*)` 放进仓库根 `.claude/settings.local.json`，从子目录启动后没拦住**
   - 相对模式始终以当前启动目录为锚点，而非配置文件所在目录。跨子目录通用的个人规则请改用双斜杠绝对路径，如 `Read(//path/to/repo/**/vendor/**/*)`。
5. **装了 LSP 插件但编辑文件后没有任何诊断提示**
   - 先运行 `/plugin` 打开 **Errors** 标签页，若看到 `Executable not found in $PATH: "<binary>"`，说明语言服务器未安装或不在启动 `claude` 的 Shell `PATH` 中；
   - 确认运行环境为终端会话（云端会话不启动插件语言服务器）；
   - Monorepo 下如果出现大量误报「import unresolved」，需按语言服务器自身要求检查项目根 `tsconfig.json` / `pyrightconfig.json` 或工作区配置。
6. **配置了 `worktree.sparsePaths` 后找不到根配置或报错**
   - 检查是否漏掉了 `".claude"` 目录；同时确认数组里只填目录路径，不要填入单个文件路径。

---

## 八、参考资料

- [Set up Claude Code in a monorepo or large codebase - Claude Code Docs](https://code.claude.com/docs/en/large-codebases)
- [Code intelligence plugins - Claude Code Docs](https://code.claude.com/docs/en/plugins/code-intelligence)
- [Run parallel sessions with worktrees - Claude Code Docs](https://code.claude.com/docs/en/worktrees)
- [How Claude remembers your project - Claude Code Docs](https://code.claude.com/docs/en/memory)
- [Configure permissions - Claude Code Docs](https://code.claude.com/docs/en/permissions)
- [Extend Claude with skills - Claude Code Docs](https://code.claude.com/docs/en/skills)
