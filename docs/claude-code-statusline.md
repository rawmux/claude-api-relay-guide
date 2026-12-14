# Claude Code 自定义状态栏实战指南：实时监控上下文、缓存命中率与费用

在终端里连续跑 Claude Code 时，很多隐性开销和中断往往发生在「无感」状态：上下文不知不觉逼近自动压缩线导致缓存重建；某个工具列表变动让 Prompt Cache 连续失效却没察觉；同时开着多个 Git Worktree 或会话分不清当前分支和预算消耗。

Claude Code 内置了自定义状态栏（`statusLine`），可以在界面底部常驻显示由本地脚本渲染的实时数据。本文依据 Claude Code 官方文档编写（字段结构、版本号与配置参数核对于 **2026 年 12 月**），整理 `statusLine` 的配置方式、核心 JSON 字段、防卡顿脚本模板及常见空白/截断排查。

---

## 一、工作原理与两种配置方式

状态栏通过本地执行你指定的 Shell 命令或脚本工作：Claude Code 将当前会话的 JSON 状态通过标准输入（`stdin`）传给脚本，再把脚本输出到标准输出（`stdout`）的内容渲染在底部状态区。**状态栏完全在本地运行，不消耗任何 API token**，但在打开帮助菜单或权限确认弹窗等界面交互时会暂时隐藏。

### 1. 自动生成：`/statusline` 命令

在交互会话里直接用自然语言描述需求，Claude Code 会自动在 `~/.claude/` 下生成脚本并写入配置：

```text
/statusline show model name, prompt cache hit ratio, cost, and context percentage with a progress bar
```

生成和修改文件期间若弹出权限确认，按提示放行即可。

### 2. 手动配置：`settings.json`

在用户级配置 `~/.claude/settings.json` 或项目级 `.claude/settings.json` 中添加 `statusLine` 对象：

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 2,
    "refreshInterval": 5,
    "hideVimModeIndicator": false
  }
}
```

配置字段说明：

| 字段 | 类型 / 默认值 | 作用说明 |
|---|---|---|
| `type` | `"command"` | 固定填 `"command"` |
| `command` | 字符串（必填） | 脚本路径或内联 Shell 命令（Windows 下若装有 Git Bash 须写正斜杠路径，见下文避坑） |
| `padding` | 整数（默认 `0`） | 额外左右内边距（单位：字符列），叠加在界面固有边距之上 |
| `refreshInterval` | 整数（最小 `1`） | 除事件触发外，每隔 N 秒主动刷新一次（适合展示时钟，或主会话空闲等待后台子代理期间同步 Git 状态）；不填则仅按事件刷新 |
| `hideVimModeIndicator` | 布尔值 | 设为 `true` 时隐藏输入框下方自带的 `-- INSERT --` 提示，避免与状态栏自定义渲染的 `vim.mode` 重复 |

如果只需要极简单行状态栏，也可以直接写内联 `jq` 命令，无需单独脚本文件：

```json
{
  "statusLine": {
    "type": "command",
    "command": "jq -r '\"[\\(.model.display_name)] \\(.context_window.used_percentage // 0)% context\"'"
  }
}
```

**停用方式**：在会话中执行 `/statusline delete`（或 `clear` / `remove it`），或者手动从 `settings.json` 删除 `statusLine` 字段。

> [!NOTE]
> 配置自定义状态栏后，状态栏渲染在底部内置徽章的上方独立一行，但界面会隐藏部分默认底部提示（例如 `? for shortcuts` 和语音听写提示 `hold space to speak`）。如果只是想在对话出现特定 ID 时在页脚生成可点击链接，无需写脚本，改配 `footerLinksRegexes` 即可。

---

## 二、刷新时机、输出能力与终端宽度适配

### 1. 触发刷新与防抖机制

脚本在会话启动或恢复时会先执行一次，之后在以下事件发生时重新运行：

- 收到新的助手（assistant）消息
- `/compact` 压缩完成
- 权限模式切换或 Vim 模式切换
- 修改了 `settings.json` 中的 `statusLine.command`
- 到达 `refreshInterval` 设定的定时周期
- 上一次收到的 `rate_limits.*.resets_at` 到期，或 `prompt_cache.expires_at` 过期

Claude Code 对刷新做了 **300ms 防抖**：短时间连续触发会合并为一次执行；只有直接修改 `command` 字段会跳过防抖立即运行。若上一次脚本还没退出就触发了新一轮更新，Claude Code 会直接取消正在运行的旧脚本。

### 2. 多行、颜色与可点击超链接（OSC 8）

脚本向 `stdout` 打印的内容支持三类扩展能力：

- **多行输出**：每次 `echo` 或 `print` 会渲染为独立的一行。
- **ANSI 颜色**：例如 `\033[32m`（绿）、`\033[33m`（黄）、`\033[31m`（红）、`\033[0m`（重置）。
- **OSC 8 可点击链接**：支持 iTerm2、Kitty、WezTerm 等终端（macOS 按 `Cmd+点击`，Windows/Linux 按 `Ctrl+点击`；macOS 自带 `Terminal.app` 不支持）。Bash 中建议用 `printf '%b'` 替代 `echo -e`，格式如下：

```bash
printf '%b' "\e]8;;https://github.com/org/repo\arepo\e]8;;\a\n"
```

如果终端本身支持 OSC 8 但链接无法点击，可在启动时强制开启检测：

```bash
FORCE_HYPERLINK=1 claude
```

### 3. 终端宽度与截断控制

状态栏脚本不直接连接终端设备（TTY），因此调用 `stty size` 获取终端宽高会失败。Claude Code 会在每次执行脚本时把最新终端尺寸写入环境变量 `COLUMNS` 和 `LINES`。

为防止输出行被截断成 `...`，可用宽度需至少扣除界面两侧预留的 **4 列**以及 `2 * padding`：

```bash
max_width=$((COLUMNS - 4))
```

在 80 列宽的终端且 `padding` 为 `0` 时，`max_width` 为 `76`。计算文本宽度时，诸如 `📁` 等 Emoji 需按 2 列宽度估算。

---

## 三、标准输入 JSON 核心字段与版本要求

Claude Code 通过 `stdin` 传给脚本的 JSON 包含模型、工作区、上下文、费用、缓存、速率限制与 PR/Worktree 状态。以下是日常监控最常用的字段清单：

| 类别 | 字段路径 | 说明与版本/边界条件 |
|---|---|---|
| 模型 | `model.id`, `model.display_name` | 当前模型 ID（如 `claude-opus-5-5`）及界面显示名 |
| 工作区 | `workspace.current_dir`, `workspace.project_dir`, `workspace.added_dirs` | 当前目录、启动项目目录及 `--add-dir` / `/add-dir` 追加目录列表 |
| 仓库标识 | `workspace.repo.{host,owner,name}` | 从 `origin` 远程解析的主机、组织/路径与仓库名（自 **v2.1.260** 起支持 GitLab 嵌套子组完整路径） |
| 上下文窗口 | `context_window.{used_percentage,remaining_percentage,context_window_size}` | **v2.1.336+** 起本地会话的 `used_percentage` 基于自动压缩窗口计算（关闭自动压缩时按 `context_window_size` 计算） |
| Token 明细 | `context_window.{total_input_tokens,total_output_tokens}`, `context_window.current_usage` | 最近一次 API 响应的输入总计与分项（`input_tokens`、`cache_creation_input_tokens`、`cache_read_input_tokens`、`output_tokens`）；首次响应前或 `/compact` 后为 `null` 或 `0` |
| 200K 标记 | `exceeds_200k_tokens` | 最近一次响应的输入+缓存+输出总和是否超过 200k 固定阈值 |
| 会话费用 | `cost.{total_cost_usd,total_duration_ms,total_api_duration_ms,total_lines_added,total_lines_removed}` | 客户端按目录价或 `modelPricing` 估算的累计费用（`/clear` 后归零，可能与实际账单存在差异）及总耗时/API 等待耗时 |
| 缓存统计 | `prompt_cache.{warm,caching_observed,ttl,expires_at,requests,misses,expected_rebuilds,hit_ratio,cache_write_tokens,miss_recache_tokens,recache_tokens_if_cold}` | **v2.1.251+** 提供的主对话缓存统计（不含子代理）；未收到主对话首次响应前该字段不存在 |
| 失效归因 | `prompt_cache.last_miss_cause`, `prompt_cache.miss_causes` | **v2.1.260+** 提供的最近一次缓存失效原因（如 `tools_changed`、`system_prompt_changed`、`ttl_expired_5m`、`likely_server_side`）及工具/系统提示词增减量 |
| 推理与模式 | `fast_mode`, `effort.level`, `thinking.enabled`, `output_style.name`, `vim.mode`, `agent.name` | 快速模式、当前 `effort` 档位（不含子代理或 `ultrathink` 临时覆盖）、扩展思考、输出风格、Vim 模式及 `--agent` 名称 |
| 限流与预算 | `rate_limits.five_hour`, `rate_limits.seven_day`, `rate_limits.spend_limit` | 仅订阅账号或带消费上限的 Claude apps gateway 在首次响应后提供；`spend_limit` 百分比与 `resets_at` 需 **v2.1.251+**，`used_usd`/`limit_usd`/`period` 需客户端与网关均为 **v2.1.284+**（**v2.1.295** 前禁用非必要流量开关会隐藏美元字段） |
| PR / MR | `pr.{number,url,review_state,kind}` | 当前分支关联的未关闭 PR/MR；GitLab MR（`kind: "mr"`）需 **v2.1.234+** |
| Worktree | `worktree.{name,path,branch,original_cwd,original_branch}`, `workspace.git_worktree` | `worktree.*` 仅在 Claude Code Worktree 会话中存在；`workspace.git_worktree` 对任意 `git worktree add` 目录均生效 |

> [!IMPORTANT]
> 首次 API 响应返回之前，`context_window.current_usage`、`used_percentage` 可能为 `null`，而 `prompt_cache`、`rate_limits`、`pr`、`worktree`、`session_name` 等字段在无数据时可能直接缺省。脚本中必须用条件读取或默认值兜底（如 `jq` 的 `// 0`、`// empty`）。

---

## 四、可直接复制的实战脚本模板

由于 `statusLine` 在活跃对话期间会频繁触发，如果每次都在仓库里直接跑 `git branch` 和 `git diff`，大仓库容易产生延迟甚至被新一轮防抖中断。下面两套模板同时包含：**基于 `session_id` 的 5 秒 Git 状态缓存**、**彩色上下文进度条**、**Prompt Cache 命中率与失效告警**，以及**费用/耗时展示**。

### 1. Bash + `jq` 双行监控脚本（macOS / Linux）

保存为 `~/.claude/statusline.sh`：

```bash
#!/usr/bin/env bash
set -u

input=$(cat)

MODEL=$(printf '%s' "$input" | jq -r '.model.display_name // "Claude"')
DIR=$(printf '%s' "$input" | jq -r '.workspace.current_dir // "."')
SESSION_ID=$(printf '%s' "$input" | jq -r '.session_id // "default"')
PCT=$(printf '%s' "$input" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)
COST=$(printf '%s' "$input" | jq -r '.cost.total_cost_usd // 0')
DURATION_MS=$(printf '%s' "$input" | jq -r '.cost.total_duration_ms // 0')

CACHE_OBS=$(printf '%s' "$input" | jq -r '.prompt_cache.caching_observed // false')
CACHE_WARM=$(printf '%s' "$input" | jq -r '.prompt_cache.warm // false')
CACHE_TTL=$(printf '%s' "$input" | jq -r '.prompt_cache.ttl // empty')
HIT_RATIO=$(printf '%s' "$input" | jq -r '.prompt_cache.hit_ratio // empty')
MISSES=$(printf '%s' "$input" | jq -r '.prompt_cache.misses // 0')
MISS_CAUSE=$(printf '%s' "$input" | jq -r '(.prompt_cache.last_miss_cause.causes // []) | join(",")')

CYAN='\033[36m'
GREEN='\033[32m'
YELLOW='\033[33m'
RED='\033[31m'
GRAY='\033[90m'
RESET='\033[0m'

# 按上下文占用率切换进度条颜色
if [ "$PCT" -ge 90 ] 2>/dev/null; then
  BAR_COLOR="$RED"
elif [ "$PCT" -ge 70 ] 2>/dev/null; then
  BAR_COLOR="$YELLOW"
else
  BAR_COLOR="$GREEN"
fi

FILLED=$((PCT / 10))
[ "$FILLED" -gt 10 ] && FILLED=10
[ "$FILLED" -lt 0 ] && FILLED=0
EMPTY=$((10 - FILLED))

FILL=""
PAD=""
[ "$FILLED" -gt 0 ] && printf -v FILL "%${FILLED}s"
[ "$EMPTY" -gt 0 ] && printf -v PAD "%${EMPTY}s"
BAR="${FILL// /█}${PAD// /░}"

# 用 session_id 隔离并缓存 5 秒 Git 状态，避免多会话串味或频繁扫描大仓库
GIT_CACHE="/tmp/claude-statusline-git-${SESSION_ID}"
CACHE_MAX_AGE=5
NOW=$(date +%s)
# 注意：Linux 的 stat -c %Y 必须写在 macOS 的 stat -f %m 前面
MTIME=$(stat -c %Y "$GIT_CACHE" 2>/dev/null || stat -f %m "$GIT_CACHE" 2>/dev/null || echo 0)

if [ ! -f "$GIT_CACHE" ] || [ $((NOW - MTIME)) -gt "$CACHE_MAX_AGE" ]; then
  if git -C "$DIR" rev-parse --git-dir >/dev/null 2>&1; then
    BRANCH=$(git -C "$DIR" branch --show-current 2>/dev/null)
    STAGED=$(git -C "$DIR" diff --cached --numstat 2>/dev/null | wc -l | tr -d ' ')
    MODIFIED=$(git -C "$DIR" diff --numstat 2>/dev/null | wc -l | tr -d ' ')
    printf '%s|%s|%s\n' "$BRANCH" "$STAGED" "$MODIFIED" > "$GIT_CACHE"
  else
    printf '||\n' > "$GIT_CACHE"
  fi
fi

IFS='|' read -r BRANCH STAGED MODIFIED < "$GIT_CACHE"
GIT_SEG=""
if [ -n "$BRANCH" ]; then
  GIT_SEG=" | ${BRANCH}"
  [ "${STAGED:-0}" -gt 0 ] 2>/dev/null && GIT_SEG="${GIT_SEG} ${GREEN}+${STAGED}${RESET}"
  [ "${MODIFIED:-0}" -gt 0 ] 2>/dev/null && GIT_SEG="${GIT_SEG} ${YELLOW}~${MODIFIED}${RESET}"
fi

# 拼接 Prompt Cache 监控段
CACHE_SEG="${GRAY}cache:wait${RESET}"
if [ "$CACHE_OBS" = "true" ] && [ -n "$HIT_RATIO" ]; then
  HIT_PCT=$(awk -v r="$HIT_RATIO" 'BEGIN { printf "%.0f", r * 100 }')
  if [ "$CACHE_WARM" = "true" ]; then
    WARM_TAG="${GREEN}warm(${CACHE_TTL:-5m})${RESET}"
  else
    WARM_TAG="${YELLOW}cold${RESET}"
  fi
  CACHE_SEG="cache:${HIT_PCT}% ${WARM_TAG}"
  if [ "$MISSES" -gt 0 ] 2>/dev/null; then
    CAUSE_HINT=""
    [ -n "$MISS_CAUSE" ] && CAUSE_HINT=":${MISS_CAUSE}"
    CACHE_SEG="${CACHE_SEG} ${RED}miss=${MISSES}${CAUSE_HINT}${RESET}"
  fi
fi

MINS=$((DURATION_MS / 60000))
SECS=$(((DURATION_MS % 60000) / 1000))
COST_FMT=$(printf '$%.2f' "$COST")

printf '%b\n' "${CYAN}[${MODEL}]${RESET} ${DIR##*/}${GIT_SEG}"
printf '%b\n' "${BAR_COLOR}${BAR}${RESET} ${PCT}% | ${CACHE_SEG} | ${YELLOW}${COST_FMT}${RESET} | ${MINS}m${SECS}s"
```

赋权并写入配置：

```bash
chmod +x ~/.claude/statusline.sh
```

### 2. Python 3 零依赖脚本（不依赖 `jq`，跨平台适用）

如果本机或团队环境不想额外安装 `jq`，可以直接用标准库写 `~/.claude/statusline.py`：

```python
#!/usr/bin/env python3
import json
import os
import subprocess
import sys
import time

data = json.load(sys.stdin)

model = (data.get("model") or {}).get("display_name") or "Claude"
workspace = data.get("workspace") or {}
cur_dir = workspace.get("current_dir") or "."
dir_name = os.path.basename(cur_dir.rstrip("/\\")) or cur_dir
session_id = data.get("session_id") or "default"

ctx = data.get("context_window") or {}
pct = int(ctx.get("used_percentage") or 0)
cost = float((data.get("cost") or {}).get("total_cost_usd") or 0.0)
duration_ms = int((data.get("cost") or {}).get("total_duration_ms") or 0)

CYAN, GREEN, YELLOW, RED, GRAY, RESET = (
    "\033[36m", "\033[32m", "\033[33m", "\033[31m", "\033[90m", "\033[0m"
)

bar_color = RED if pct >= 90 else YELLOW if pct >= 70 else GREEN
filled = max(0, min(10, pct // 10))
bar = "█" * filled + "░" * (10 - filled)

# 5 秒 Git 缓存（按 session_id 隔离）
cache_file = f"/tmp/claude-statusline-git-{session_id}"
if not os.path.exists(cache_file) or (time.time() - os.path.getmtime(cache_file) > 5):
    try:
        subprocess.check_output(
            ["git", "-C", cur_dir, "rev-parse", "--git-dir"],
            stderr=subprocess.DEVNULL,
        )
        branch = subprocess.check_output(
            ["git", "-C", cur_dir, "branch", "--show-current"],
            text=True, stderr=subprocess.DEVNULL,
        ).strip()
        staged_out = subprocess.check_output(
            ["git", "-C", cur_dir, "diff", "--cached", "--numstat"],
            text=True, stderr=subprocess.DEVNULL,
        ).strip()
        mod_out = subprocess.check_output(
            ["git", "-C", cur_dir, "diff", "--numstat"],
            text=True, stderr=subprocess.DEVNULL,
        ).strip()
        staged = len(staged_out.splitlines()) if staged_out else 0
        modified = len(mod_out.splitlines()) if mod_out else 0
        with open(cache_file, "w") as f:
            f.write(f"{branch}|{staged}|{modified}")
    except Exception:
        with open(cache_file, "w") as f:
            f.write("||")

with open(cache_file) as f:
    parts = (f.read().strip().split("|") + ["", "0", "0"])[:3]
branch, staged_s, mod_s = parts[0], int(parts[1] or 0), int(parts[2] or 0)

git_seg = ""
if branch:
    git_seg = f" | {branch}"
    if staged_s > 0:
        git_seg += f" {GREEN}+{staged_s}{RESET}"
    if mod_s > 0:
        git_seg += f" {YELLOW}~{mod_s}{RESET}"

pc = data.get("prompt_cache") or {}
if pc.get("caching_observed") and pc.get("hit_ratio") is not None:
    hit_pct = round(float(pc["hit_ratio"]) * 100)
    ttl = pc.get("ttl") or "5m"
    warm_tag = f"{GREEN}warm({ttl}){RESET}" if pc.get("warm") else f"{YELLOW}cold{RESET}"
    cache_seg = f"cache:{hit_pct}% {warm_tag}"
    misses = int(pc.get("misses") or 0)
    if misses > 0:
        causes = (pc.get("last_miss_cause") or {}).get("causes") or []
        cause_hint = f":{','.join(causes)}" if causes else ""
        cache_seg += f" {RED}miss={misses}{cause_hint}{RESET}"
else:
    cache_seg = f"{GRAY}cache:wait{RESET}"

mins, secs = duration_ms // 60000, (duration_ms % 60000) // 1000
print(f"{CYAN}[{model}]{RESET} {dir_name}{git_seg}")
print(f"{bar_color}{bar}{RESET} {pct}% | {cache_seg} | {YELLOW}${cost:.2f}{RESET} | {mins}m{secs}s")
```

### 3. 本地模拟数据验证命令

把脚本写入 `~/.claude/settings.json` 前，先用标准输入模拟一次官方 JSON 测试退出码与渲染结果：

```bash
echo '{
  "session_id": "test-session-abc",
  "model": {"display_name": "Sonnet 5.5"},
  "workspace": {"current_dir": "/tmp/demo-app"},
  "context_window": {"used_percentage": 42},
  "cost": {"total_cost_usd": 0.18, "total_duration_ms": 95000},
  "prompt_cache": {
    "caching_observed": true,
    "warm": true,
    "ttl": "1h",
    "hit_ratio": 0.91,
    "misses": 1,
    "last_miss_cause": {"causes": ["tools_changed"]}
  }
}' | ~/.claude/statusline.sh
```

---

## 五、常见排查与避坑清单

1. **状态栏整行空白，什么都不显示**
   - **未确认工作区信任（Workspace Trust）**：因为 `statusLine` 会执行本地 Shell 命令，未在信任弹窗点击确认前，状态栏会保持空白。用 `claude --debug` 启动可见日志 `Status line command skipped: workspace trust not accepted`。
   - **被 Hook 全局开关屏蔽**：如果非托管配置里设置了 `disableAllHooks: true`，或管理员策略开启了 `allowManagedHooksOnly`，用户自定义 `statusLine` 会静默失效，仅保留托管策略里的 `statusLine`。
   - **脚本自身错误或写到 `stderr`**：Claude Code 只在脚本以退出码 `0` 结束且 `stdout` 非空时才渲染。检查是否遗漏 `chmod +x`，并用 `claude --debug` 查看每次调用的 `stderr` 与首轮退出码。
   - **Windows Git Bash 反斜杠被转义**：Windows 下存在 Git Bash 时，`C:\Users\name\script.sh` 中的反斜杠会被当作转义符吃掉且静默失败，必须改写为正斜杠 `C:/Users/name/script.sh` 或 `~/`。

2. **显示 `--`、0% 或缓存字段一直为空**
   - 首次 API 请求完成前，`used_percentage` 和 `current_usage` 为 `null`，`prompt_cache` 和 `rate_limits` 尚未生成；执行 `/compact` 后 `current_usage` 也会短暂清零直到下一次请求完成。
   - 若多轮对话后 `prompt_cache.caching_observed` 仍为 `false`，说明当前对话未启用提示词缓存，或上游网关/接口响应未透传缓存计数（可结合 [Prompt Caching 原理与命中排查](prompt-caching.md) 和根目录 `check_relay.py` 验证）。

3. **状态栏百分比和 `/context` 数值不一致**
   - `statusLine` 展示的是**最近一次 API 响应返回**时的上下文占比；而 `/context` 命令会把那次响应之后新输入的本地消息估算在内，因此 `/context` 读数通常会略高一些，属正常现象。

4. **多会话缓存文件名误用进程 PID**
   - 千万不要用 `$$`、`os.getpid()` 或 `process.pid` 作为缓存文件名后缀：每次刷新都会启动新子进程，PID 每次都变，缓存形同虚设。必须改用输入 JSON 里的 `session_id`，既能在单会话内复用，又不会与并发目录冲突。

5. **通知栏与输出乱码**
   - 未开启全屏渲染模式（fullscreen rendering）时，MCP 报错、上下文不足警告与 verbose 模式下的 token 计数会与状态栏共享同一行（过宽时通知会自动折到下一行）。
   - 多行状态栏叠加复杂 ANSI 颜色或 OSC 8 转义序列时，在高频界面重绘下偶发错乱；出现乱码时可先退回单行纯文本定位。

---

## 六、参考资料

- [Customize your status line - Claude Code Docs](https://code.claude.com/docs/en/statusline)
- [How Claude Code uses prompt caching - Claude Code Docs](https://code.claude.com/docs/en/prompt-caching)
- [Manage costs effectively - Claude Code Docs](https://code.claude.com/docs/en/costs)
