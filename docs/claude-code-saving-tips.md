# Claude Code 省钱设置与上下文控制指南

Claude Code 按实际消耗的 API token 计费（订阅计划则计入对应额度）。根据 Anthropic 官方企业部署统计，开发者在 Claude Code 上的平均消耗约为每天 **$13**、每月 **$150–$250**，90% 的用户控制在每天 **$30** 以下。实际账单高低主要取决于三件事：上下文是否持续膨胀、Prompt Caching 命中率是否稳定，以及模型与思考强度（`effort`）是否匹配任务复杂度。

本文依据 Anthropic 与 Claude Code 官方文档（数字与参数截至 2026 年 11 月），整理可直接复制的配置文件、Hook 截断脚本、会话管理命令与子代理分流策略。

---

## 一、可直接复制的配置模板

如果你希望先快速落地一套低开销默认配置，可以按作用域分别写入用户级和项目级配置文件。

### 1. 用户级全局配置（`~/.claude/settings.json`）

适用于本机所有项目，负责收紧自动压缩阈值、把子代理默认分流到轻量模型，并按需指定主会话缓存时长（不要把个人密钥放进项目级 `.claude/settings.json`）：

```json
{
  "autoCompactWindow": 200000,
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1",
    "CLAUDE_CODE_SUBAGENT_EFFORT": "low"
  }
}
```

参数说明：

- `"autoCompactWindow": 200000`：将所有模型的自动压缩窗口收紧到 `200,000` tokens，避免 1M 上下文模型在无感知的情况下膨胀到接近百万 token。
- `CLAUDE_CODE_SUBAGENT_MODEL`：为未显式指定模型的子代理、Agent Team 成员与工作流代理指定默认模型（此处设为 `haiku`）。自 Claude Code v2.1.251 起，子代理定义文件中的 `model` 字段或调用时传入的模型优先级高于该变量；加上 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`（v2.1.257+）可统一强制覆盖。
- `CLAUDE_CODE_SUBAGENT_EFFORT`（v2.1.315+）：将子代理默认思考强度设为 `low`（不适用于 fork 代理和队友）。

### 2. 项目级仓库配置（`.claude/settings.json`）

可提交进 Git 仓库共享给团队成员，用于屏蔽已入库的构建产物、生成代码与第三方依赖，以及大型 Monorepo 中无关子包的说明文档：

```json
{
  "permissions": {
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)",
      "Read(./**/*.generated.*)",
      "Read(./**/vendor/**/*)"
    ]
  },
  "claudeMdExcludes": [
    "**/packages/legacy-*/**"
  ]
}
```

保存配置后，在 Claude Code 交互界面中运行以下斜杠命令确认是否生效：

- `/status`：查看当前加载的配置文件来源。
- `/context`：查看系统提示词、`CLAUDE.md`、MCP 工具及当前对话各自占用的上下文体积。
- `/usage`：查看当次会话的 token 消耗、预估费用与缓存命中统计。

---

## 二、会话清理与压缩：控制历史上下文与缓存生命周期

Claude Code 每一轮对话都会把系统提示词、项目上下文（`CLAUDE.md`、auto memory 等）、历史消息与工具返回重新发送给模型一次。虽然官方默认开启了 Prompt Caching，但缓存只降单价、不减数量；如果上下文滚到数十万 token，哪怕命中缓存也依然是一笔持续开销，且一旦缓存过期重算代价极高。

### 1. 理解缓存有效期（TTL）与热/冷压缩差异

Claude Code 会将请求分为「主会话」和「其他请求（子代理、压缩、后台任务等）」两个桶分别设定缓存 TTL：

| 请求桶 | Claude 订阅（套餐额度内） | API Key、超额用量积分或云厂商 |
|---|---|---|
| 主会话（交互、`-p`、Agent SDK） | `1h`（1 小时） | `5m`（5 分钟） |
| 其他请求（子代理、压缩、工作流等） | `5m`（少数服务端辅助请求为 `1h`） | `5m`（5 分钟） |

用 API Key 或第三方网关接入时，主会话默认缓存有效期只有 **5 分钟**。停下来超过 5 分钟再继续提问或触发 `/compact`，已有前缀已过期，下一轮会按未命中重新写入缓存。

如果工作节奏经常间隔超过 5 分钟（例如边查资料边改代码），可以权衡后把主会话缓存延长到 1 小时（1 小时缓存写单价是基础输入的 `2x`，5 分钟为 `1.25x`；只要会跨越 5 分钟停顿并继续复用长上下文，1 小时通常更省）：

```json
{
  "promptCacheTtl": "1h",
  "subagentPromptCacheTtl": "5m"
}
```

> 说明：`promptCacheTtl` 与 `subagentPromptCacheTtl`（以及对应的环境变量 `CLAUDE_CODE_PROMPT_CACHE_TTL`、`CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL`）均需要 Claude Code v2.1.242 及以上版本；若通过 `ANTHROPIC_BASE_URL` 接入网关，网关必须原样透传 `anthropic-beta` 请求头，1 小时缓存才能生效。

### 2. 日常必用的四个上下文操作

1. **切换无关任务时立刻 `/clear`**：不要在一个会话里从早聊到晚。需要保留当前进度时，先执行 `/rename <名称>` 命名，再执行 `/clear` 开启新会话，后续随时用 `/resume` 找回。自 v2.1.211 起，`/clear` 会同步重置 `/usage` 中的当次会话费用统计。
2. **在缓存还热的时候主动 `/compact`**：原生 1M 上下文模型（如 Fable 系列、Sonnet 5 及以上、Haiku 5.5、Opus 4.7 及以上）默认到约 **967K tokens** 才会触发自动压缩。建议在完成一个阶段任务后立刻主动运行 `/compact`，并附带保留重点的指令：
   ```text
   /compact 保留修改过的文件路径、关键接口契约以及尚未通过的测试报错
   ```
   也可以把长期压缩偏好直接写进项目根目录 `CLAUDE.md`：
   ```markdown
   # Compact instructions

   When you are using compact, please focus on test output and code changes
   ```
3. **用 `/autocompact` 或环境变量锁死压缩窗口**：
   - 在会话内执行 `/autocompact 200k`：自 v2.1.288 起，该命令会把阈值按当前模型保存到用户设置中的 `modelSettings` 下（恢复默认可用 `/autocompact auto`）。
   - 启动时临时指定：`claude --autocompact 200k`。
   - 脚本或环境变量强制指定：`export CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`（v2.1.304+ 支持 `200k` 写法）。
   - 若完全不需要 1M 窗口，可设置 `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`，让原本默认 1M 的模型回落到 `200K` 窗口并在接近 200K 时触发压缩。
4. **方向走偏优先用 `/rewind` 或双击 `Escape`**：`/rewind` 会把对话截断回之前的某个回合，由于截断后的历史前缀在刚才的对话中一直处于保活状态，下一轮可以直接命中原有缓存；而 `/compact` 需要额外发一次摘要请求并重建新的对话缓存。

此外，在开启 1 小时 TTL 的会话中如果长时间闲置，Claude Code 可能会执行后台闲置压缩（idle compaction）。如果不希望在闲置时自动触发额外压缩调用，可在 `settings.json` 中加入 `"idleCompaction": false`（需 v2.1.290+）。

---

## 三、减少无关文件、规则与命令输出的加载

### 1. 屏蔽构建产物与已入库大文件

Claude Code 内置搜索默认跳过 `.gitignore` 中的目录（如 `node_modules/`）。但已经提交进仓库的打包目录、代码生成产物或 vendored SDK，需要通过 `.claude/settings.json`（团队共享）或 `.claude/settings.local.json`（仅本地生效）里的 `permissions.deny` 添加 `Read` 规则来拦截：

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

注意两条官方边界：

- 目录规则末尾建议写成 `/**/*` 而不是 `/**`，这样只禁止读取里面的文件，Claude 仍可执行 `ls` 或 `cd` 查看目录结构。
- `Read` 拒绝规则覆盖内置的文件读写工具以及 `cat`、`head`、`grep`、`find` 等命令中作为参数传入的路径，但**拦不住**在 Bash 里直接跑全目录 `grep -r` 或子进程自开文件；提问时仍应明确指明目标目录和文件名。

### 2. 控制 `CLAUDE.md` 体积，按需加载规则与 Skills

项目根目录的 `CLAUDE.md` 会在每次会话启动时自动加载，官方建议控制在 **200 行以内**。

- **按目录拆分**：将只针对后端或前端子模块的约定放进子目录的 `CLAUDE.md`（从根目录启动时按需加载），或放进 `.claude/rules/` 并用 `paths:` frontmatter 限定生效路径。
- **低频流程放进 Skills**：像发版检查、数据库迁移、PR 审查规范这类只在特定任务才用的长文档，整理为 Skill，仅在触发时才进入上下文。
- **大型 Monorepo 排除无关包**：使用 `claudeMdExcludes` 跳过其他团队的包或历史遗留目录（例如 `"**/packages/web/**"`）。

### 3. 精简 MCP、启用 LSP 插件并截断测试长日志

- **按需启用 MCP，优先 CLI 工具**：默认情况下 supported models 会延迟加载 MCP 工具定义，但仍可通过 `/context` 核对占用，并用 `/mcp` 禁用暂不使用的服务。对于 `gh`、`aws`、`gcloud`、`sentry-cli` 等自带高可读输出的命令行工具，直接让 Claude 调用 CLI 通常比挂载对应 MCP 更省上下文。
- **安装代码智能插件（Code Intelligence）**：在强类型语言中，与其让模型反复 grep 再通读多个候选文件找定义，不如接入语言服务器（LSP）直接跳转到定义并获取类型报错。例如安装官方 TypeScript LSP 插件：
  ```text
  /plugin install typescript-lsp@claude-plugins-official
  ```
- **用 `PreToolUse` Hook 截断长测试输出**：官方提供了一个直接可用的过滤脚本，只保留 `npm test`、`pytest`、`go test` 输出的最后 `100` 行，避免几千行构建日志把上下文塞满。

创建脚本 `~/.claude/hooks/filter-test-output.sh` 并赋予执行权限（`chmod +x ~/.claude/hooks/filter-test-output.sh`）：

```bash
#!/bin/bash
input=$(cat)
cmd=$(echo "$input" | jq -r '.tool_input.command')

# If running tests, keep only the last 100 lines
pattern='^(npm test|pytest|go test)( [^;&|<>`$#\\[:cntrl:]]*)?$'
if [[ "$cmd" =~ $pattern ]]; then
  filtered_cmd="$cmd 2>&1 | tail -n 100"
  echo "$input" | jq --arg filtered "$filtered_cmd" \
    '{hookSpecificOutput: {hookEventName: "PreToolUse", updatedInput: (.tool_input + {command: $filtered})}}'
else
  echo "{}"
fi
```

在 `~/.claude/settings.json` 中注册该 Hook：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/filter-test-output.sh"
          }
        ]
      }
    ]
  }
}
```

配置完成后在会话内执行 `/hooks`，确认该脚本出现在 `PreToolUse` 列表中即可。

---

## 四、选对模型、调低 Effort 与子代理分流

截至 2026 年 11 月，Anthropic 官方主力模型单价如下（美元 / 百万 token，完整表见 README 第三节）：

| 模型 | 基础输入 | 5 分钟缓存写 | 1 小时缓存写 | 缓存读（倍率） | 输出（含思考） |
|---|---|---|---|---|---|
| Claude Haiku 5.5（≤100K tokens） | `$0.10` | `$0.125` | `$0.20` | `$0.01`（`0.1x`） | `$0.50` |
| Claude Haiku 5.5（>100K tokens） | `$0.50` | `$0.625` | `$1.00` | `$0.05`（`0.1x`） | `$2.50` |
| Claude Sonnet 5.5 | `$2.00` | `$2.50` | `$4.00` | `$0.10`（`0.05x`） | `$10.00` |
| Claude Opus 5.5 | `$4.00` | `$5.00` | `$8.00` | `$0.20`（`0.05x`） | `$20.00` |
| Claude Fable 5.2 | `$8.00` | `$10.00` | `$16.00` | `$0.20`（`0.025x`） | `$40.00` |

围绕模型与思考配置，有四个很容易影响账单的官方机制：

### 1. 不要在长会话中途频繁用 `/model` 切模型

提示缓存是**按模型隔离**的。一旦在已有几十万上下文的会话中途从 Sonnet 切成 Opus（或使用 `opusplan` 模式在规划与执行间切换），下一轮会触发整段对话缓存失效并按新模型重新写入缓存。

更省钱的做法是：**日常主力固定在 Sonnet 5.5（或新开一个独立会话用 Opus 5.5 攻关），单会话内优先调节 `/effort`**。

### 2. 优先调 `/effort`，了解哪些情况会保住或破坏缓存

- Opus 5.5、Sonnet 5.5、Haiku 5.5 与 Fable 5.2 均默认 `medium` 档，支持 `low`、`medium`、`high`、`xhigh`、`max` 五档。
- 思考 token 按**输出单价**（输入的 5 倍）计费，而且在 **Opus 5.5、Sonnet 5.5、Haiku 5.5 和 Fable 系列上无法关闭扩展思考**（设置 `MAX_THINKING_TOKENS=0` 或 `alwaysThinkingEnabled: false` 均无效，传入正数 `MAX_THINKING_TOKENS` 也会被自适应推理忽略）。
- 简单改名、补小测试时敲 `/effort low` 即可；复杂疑难排障再切 `/effort high` 或在单条提示词里加入 `ultrathink`（仅对当前这一轮生效，不会持久提高后续轮次的开销；如需禁用该关键词可用 `CLAUDE_CODE_DISABLE_ULTRATHINK=1`）。
- **缓存兼容性**：通过 API Key 或 Claude 订阅直连 Anthropic 时，在 Fable 5.1+、Opus 5.5、Sonnet 5.5、Haiku 5.5 上切换 `effort` **不会破坏已有缓存**；但在 Amazon Bedrock、Google Cloud Agent Platform、Claude apps gateway，或设置了 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 时，切换 `effort` 仍会导致缓存重建。

### 3. 子代理默认分流到 Haiku，并留意 100K 阶梯线

把搜代码、跑测试、翻长日志等高输出/高噪声操作交给子代理时，主会话只接收摘要结果，能明显压低主上下文膨胀速度。但如果不做限制，子代理默认继承主会话模型（比如跟着烧 Opus）。

除了在 `~/.claude/settings.json` 中设置 `CLAUDE_CODE_SUBAGENT_MODEL=haiku` 与 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`，还可以留意一点：Haiku 5.5 提示长度一旦超过 **100,000 tokens**，输入输出与缓存单价会全部跳升 **5 倍**（输入从 `$0.10` 涨到 `$0.50`），因此应让子代理聚焦单个检索或测试任务，不要往同一个子代理里塞进超长历史。

### 4. 谨慎开启 Agent Teams 与 Fast Mode

- **Agent Teams**（`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`）：每个 teammate 独立维护自己的上下文窗口并自动加载 `CLAUDE.md`、MCP 和 Skills。官方统计在 plan 模式下，Agent Teams 约消耗标准会话 **7 倍** 的 token；不需要并行协作时保持关闭即可。
- **Fast Mode**（`/fast`）：将输出速度提升至最高 2.5 倍，但全量 token 单价翻倍，且标准速度与 Fast Mode **各自独立缓存**，会话中途开关 `/fast` 会导致已有对话重算。

---

## 五、日常排查命令与预算兜底

### 1. 查看缓存命中率与未命中原因

在会话中输入 `/usage`（v2.1.251+），Session 区块会输出一行 `Prompt cache (main)` 统计：

- 显示本会话已发请求数、来自缓存的输入占比、缓存未命中次数与最近一次未命中的时间、重写入的 token 数，以及当前缓存是 `warm` 还是 `cold`。
- 从 Claude Code v2.1.260 起，若能定位到最近一次未命中的原因，还会直接给出提示（例如 `likely cause: tool definitions changed`）。
- 订阅用户如果在 `/usage` 底部看到 `f to fix ...` 提示（v2.1.305+），按 `f` 即可让 Claude Code 自动执行其中的 `/effort` 调整或给出缩减 `CLAUDE.md` 等可操作修改。

### 2. 用一条命令核实当前网关/环境的缓存 TTL

不确定当前接入端点走的是 `5m` 还是 `1h` 缓存时，可用非交互模式发一条极短请求，查看 `usage.cache_creation` 字段：

```bash
claude -p "hello" --output-format json
```

返回 JSON 中的 `ephemeral_5m_input_tokens` 与 `ephemeral_1h_input_tokens` 会标明本次缓存写入落在了哪个 TTL 档位（注意单次短请求可能低于最小缓存长度 512 tokens 而未写入缓存，可在包含系统提示词与项目上下文的仓库目录下运行）。

### 3. 给自动化任务设置硬预算上限

在脚本或 CI 中以非交互模式运行 Claude Code 时，建议配合 `--max-budget-usd` 限制单次调用最大花费：

```bash
claude -p "运行测试并修复失败的单元测试" --max-budget-usd 2.00
```

此外，定期运行 `/insights` 可以让 Claude Code 分析本机最近最多 200 次会话，在 `~/.claude/usage-data/report.html` 生成一份使用模式与摩擦点报告，用于定位长期重复踩坑的高耗能环节。

---

## 参考文档

- [Claude Code: Manage costs effectively](https://code.claude.com/docs/en/costs)
- [Claude Code: How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching)
- [Claude Code: Model configuration](https://code.claude.com/docs/en/model-config)
- [Claude Code: Set up Claude Code in a monorepo or large codebase](https://code.claude.com/docs/en/large-codebases)
- [Claude Code: Environment variables](https://code.claude.com/docs/en/env-vars)
- [Anthropic API: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
