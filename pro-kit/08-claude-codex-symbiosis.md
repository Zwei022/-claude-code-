# Claude Code × Codex 雙棲健檢助手 by 雷小蒙：把你的 AI 分身搬到第二顆大腦

> **ver. 1.0** ｜ **Last edited: 2026-05-24**
> ⭐ 進階｜15 分鐘｜適合已跑過 01 / 07 的學員
> 這是「**Claude Code × Codex 雙棲健檢助手 by 雷小蒙**」。它不是要你放棄 Claude Code，而是幫你把已經累積的規則、技能、工具與記憶，整理成 Codex 也能讀懂的形式。

```text
═══════════════════════════════════════════════════════════════
 Claude Code × Codex 雙棲健檢助手 by 雷小蒙 · by 雷蒙（Raymond Hou）
───────────────────────────────────────────────────────────────
 Source:      https://cc.lifehacker.tw
 Blog:        https://raymondhouch.com
 Threads:     @raymond0917
 License:     CC BY-NC-SA 4.0 · 個人使用自由；禁止商業用途
═══════════════════════════════════════════════════════════════
```

> [!IMPORTANT]
> **這份 pro-kit 是 pro-kit 07 的後續補強。**
> 07 幫你把 Claude Code 的資料層變成可攜資產；08 則幫你檢查這份資產能不能被 Codex 接住。你可以沒跑過 07 就讀這份文件，但如果你的資料還全部散在 `~/.claude/`，建議先跑 07。

---

## 你可能遇過這三個問題

1. **Claude Code 用久了很順，但一打開 Codex 又像重新訓練一個新人**：明明你的 `CLAUDE.md`、skills、MCP、memory 都已經整理過，Codex 卻讀不到。
2. **你知道 Codex 讀 `AGENTS.md`，但不知道還有哪些東西要搬**：規則可以搬，MCP 要轉格式，skills 要放到 Codex 掃描的位置，session 紀錄則不該硬同步。
3. **你想讓同一套 AI 分身跨工具使用，但怕自己把設定搞壞**：Claude Code 和 Codex 的底層概念相近，但設定檔、plugin、hooks、subagents 不是同一套格式。

這份文件就是用來做「雙棲健檢」：先盤點，再判斷，再小步遷移。

---

## 先講結論

Claude Code 和 Codex 可以雙棲，但不是安裝後自然同步。

你要做的是把原本餵給 Claude Code 的四種資料，整理成 Codex 也能讀懂的形式：

- 規則：`CLAUDE.md` 對應到 `AGENTS.md`
- 技能：`SKILL.md` 技能資料夾放到 Codex 會掃描的位置
- 工具：MCP server 設定從 Claude 的 JSON 轉成 Codex 的 TOML
- 記憶：把重要偏好沉澱成可讀文件，不要期待兩邊互讀彼此的對話紀錄

最重要的校正是：雙棲不是「兩套 App 共用同一個腦袋」，而是「用同一份可維護的知識基建，讓兩套 Agent 都能讀到該讀的東西」。

---

## 雷蒙的經驗：我的 Raymond-Agent 為什麼能雙棲

我的 Raymond-Agent 能讓 Claude Code 和 Codex 雙棲，靠的不是神奇同步，而是把 AI 協作資料拆成幾層：

- 核心規則集中寫在同一份 `CORE_RULES.md`
- Claude Code 讀 `CLAUDE.md`，Codex 讀 `AGENTS.md`，兩個檔案都指向同一份核心規則
- Skills 都放在 `000_Agent/skills/`，兩邊用 symlink 或掃描路徑讀同一批工作流程
- MCP 工具不硬同步設定檔，而是把 Claude 的 JSON 設定轉成 Codex 的 TOML
- 我的跨裝置經驗是用 iCloud + `.nosync` + 同步腳本處理對話、設定、記憶與本機快取
- 學員不一定要照用 iCloud；也可以是本機資料夾、GitHub repo、Google Drive、Dropbox，重點是讓 Agent 先找到自己的專案根目錄與同步方式
- 長期記憶用 Markdown / Memory 檔沉澱，避免只存在某一邊的聊天紀錄裡

所以重點不是「Claude 跟 Codex 互相登入」，而是把規則、技能、工具、記憶都整理成可被兩邊讀取的開放檔案。

---

## 雙棲對照表

| 類型 | Claude Code | Codex | 雙棲做法 |
| :-- | :-- | :-- | :-- |
| 專案規則 | `CLAUDE.md` | `AGENTS.md` | 最適合共用同一份內容，或讓兩個檔案都指向同一個核心規則檔 |
| 全域規則 | `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` | 可以同步內容，但要先確認兩邊都能讀到且不是空檔 |
| Claude 設定 | `~/.claude/settings.json`、專案 `.claude/settings.json` | 不適用 | 不能直接給 Codex 用 |
| Codex 設定 | 不適用 | `~/.codex/config.toml`、專案 `.codex/config.toml` | 不能直接給 Claude 用 |
| MCP 工具 | 通常在 `~/.claude.json` 或 Claude 設定中 | `~/.codex/config.toml` 的 `[mcp_servers.xxx]` | 需要從 JSON 轉成 TOML |
| Skills | `SKILL.md` 技能資料夾 | `.agents/skills`、`~/.agents/skills`，也可能有 Codex App 的 `~/.codex/skills` | 優先用同一批 `SKILL.md` 原始資料，按工具規則放到會被掃描的位置 |
| Slash commands | `~/.claude/commands/*.md`、專案 `.claude/commands/*.md` | Codex 有內建 slash commands，也可用 `$skill-name` 叫技能 | Claude 的自訂 command 不要原封不動搬；常用 prompt 應改寫成 Skill 或 Prompt 範本 |
| Sub-agent / plugin | `~/.claude/agents/`、Claude plugins | Codex subagents、Codex plugins | 概念相似，但格式不同，需逐一遷移 |
| Session 紀錄 | `~/.claude/projects/` | `~/.codex/sessions/` 或 Codex App 內部紀錄 | 不建議互相同步；只抽出決策與偏好做成記憶 |

---

## 怎麼做？

把這份文件丟給 Codex，跟它說：

> 幫我跑「Claude Code × Codex 雙棲健檢助手 by 雷小蒙」

Codex 會依序：**盤點專案位置 → 檢查規則文件 → 檢查 skills → 檢查 MCP → 檢查 memory → 檢查 slash / hooks / agents → 輸出遷移建議**。

> [!WARNING]
> 這份文件預設先做健檢，不會要求 Codex 直接修改檔案。等你確認建議後，再請 Codex 分步執行。

---

<!-- 以下是給 Codex 讀的健檢指令 -->

## 健檢指令（AI 執行區）

> **給 Codex 的總覽**：這份文件是「Claude Code × Codex 雙棲健檢助手」的執行劇本。請先盤點，不要直接修改檔案。全程使用繁體中文，先講結論，再列風險與建議。

### Step 1：先判斷專案位置與同步方式

請先回答：

1. 目前專案根目錄在哪裡？
2. 它是純本機資料夾、Git repo、iCloud、Google Drive、Dropbox，還是其他同步方式？
3. 這個專案是否有 Git remote？如果有，remote 是 private 還是 public？
4. 後續建議必須依照這個結果調整，不要照抄別人的路徑。

```bash
pwd
git rev-parse --show-toplevel 2>/dev/null || true
git remote -v 2>/dev/null || true
ls -la
```

### Step 2：檢查規則文件

請檢查專案根目錄是否同時有 `CLAUDE.md` 與 `AGENTS.md`，兩邊內容是否一致，或是否都指向同一份核心規則檔。

```bash
echo "== 專案規則 =="
ls -la CLAUDE.md AGENTS.md 2>/dev/null || true
readlink CLAUDE.md 2>/dev/null || true
readlink AGENTS.md 2>/dev/null || true
if [ -f CLAUDE.md ] && [ -f AGENTS.md ]; then
  diff -q CLAUDE.md AGENTS.md >/dev/null 2>&1 \
    && echo "專案 CLAUDE.md 與 AGENTS.md 內容一致" \
    || echo "專案 CLAUDE.md 與 AGENTS.md 不一致"
fi

echo ""
echo "== 全域規則 =="
ls -la ~/.claude/CLAUDE.md ~/.codex/AGENTS.md 2>/dev/null || true
wc -c ~/.claude/CLAUDE.md ~/.codex/AGENTS.md 2>/dev/null || true
```

### Step 3：檢查 Skills

請檢查 Claude Code 的 skills 位置，以及 Codex 可掃描的位置。

```bash
echo "== Skills =="
for dir in ~/.claude/skills ~/.agents/skills ~/.codex/skills .agents/skills; do
  if [ -d "$dir" ] || [ -L "$dir" ]; then
    echo "$dir"
    find "$dir" -maxdepth 2 -name SKILL.md 2>/dev/null | wc -l | tr -d ' '
    echo " skills"
  fi
done
```

判斷時請注意：

- 自己寫的 `SKILL.md` 最適合共享
- Claude / Codex marketplace plugin 不會自動跨工具共享
- 團隊共享 skill 建議放 `.agents/skills/`
- 個人常用 skill 可以放 `~/.agents/skills/`

### Step 4：檢查 MCP

請列出 Claude Code 與 Codex 目前的 MCP server，判斷哪些已同步、哪些缺失、哪些需要轉格式。

```bash
echo "== Claude MCP =="
if command -v jq >/dev/null 2>&1 && [ -f ~/.claude.json ]; then
  jq -r '.mcpServers // {} | keys[]' ~/.claude.json 2>/dev/null | sed 's/^/- /'
else
  echo "找不到 jq 或 ~/.claude.json"
fi

echo ""
echo "== Codex MCP =="
if [ -f ~/.codex/config.toml ]; then
  grep -E '^\[mcp_servers\.[^.]+' ~/.codex/config.toml | sed 's/^\[mcp_servers\./- /;s/\]$//'
else
  echo "找不到 ~/.codex/config.toml"
fi
```

Claude Code 常見 JSON：

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

Codex TOML：

```toml
[mcp_servers.playwright]
command = "npx"
args = ["@playwright/mcp@latest"]
```

> [!CAUTION]
> 不要把 Claude 的 MCP 設定檔直接 symlink 給 Codex。兩邊設定格式不同，最安全的方式是「讀 Claude 設定、產生 Codex TOML、再逐一測試」。

### Step 5：檢查 Memory

請檢查 Codex memory 功能是否啟用、有哪些 Claude Code 偏好應整理進 `AGENTS.md` 或 skill，以及哪些資訊只是 session 紀錄，不應硬同步。

```bash
echo "== Codex Memory =="
if [ -f ~/.codex/config.toml ]; then
  grep -nE '^\[memories\]|^\[features\]|memories *=|generate_memories|use_memories' ~/.codex/config.toml || true
fi
ls -la ~/.codex/memories 2>/dev/null || true
```

> [!IMPORTANT]
> Claude Code 和 Codex 的 session 紀錄不是穩定 API，不建議互相同步。真正值得共享的是被整理成 Markdown 的規則、決策、偏好與流程。

### Step 6：檢查 Slash commands、Hooks、Subagents

請列出 Claude Code 的 commands、hooks、agents，並判斷是否需要遷移到 Codex 的 skills、hooks、subagents 或 prompt 範本。

判斷規則：

- 常用工作流程：優先改成 `SKILL.md`
- 一次性 prompt：整理成 Prompt 範本
- hooks：不可直接複製，需確認事件名稱、輸入格式、執行環境、權限模型
- agents / plugins：概念相似，但格式不同，需逐一遷移

### Step 7：輸出健檢報告

請用以下格式輸出，不要直接修改檔案：

```text
## 現況摘要
- 專案位置：
- 同步方式：
- Claude Code 已有：
- Codex 已有：

## 風險清單
1.
2.
3.

## 建議修改清單
高優先：
-

中優先：
-

低優先：
-

## 下一步執行計畫
1. 先改哪些檔案：
2. 需要備份哪些檔案：
3. 哪些步驟要等使用者確認：
```

---

## 常見錯誤

1. 只建立 `CLAUDE.md`，忘記 `AGENTS.md`：Codex 不會因為 Claude Code 看得到就自動看得到。
2. `~/.codex/AGENTS.md` 是空檔：這不代表專案 `AGENTS.md` 失效，但全域偏好不會從空檔裡長出來。
3. 把 MCP 設定檔直接 symlink：Claude 常用 JSON，Codex 用 TOML，格式不同。
4. 把 session 紀錄當記憶同步：兩邊對話歷史不是穩定 API，應抽出決策與偏好寫成文件。
5. 以為 marketplace plugin 會跨工具共享：plugin 要分平台安裝，真正可共享的是你自己的 `SKILL.md` 與腳本。
6. 忽略 token / env：MCP server 名稱同步了，不代表憑證、OAuth、環境變數都同步。
7. 不測試就全面遷移：先挑 1 個專案、1 個 skill、1 個 MCP server 做最小可行測試。
8. 照抄別人的同步路徑：有人用本機資料夾，有人用 GitHub repo，有人用 iCloud、Google Drive 或 Dropbox。先讓 Agent 找出自己的專案根目錄與同步方式，再決定要複製、symlink、用 Git 管理，還是寫同步腳本。
9. Symlink 跨雲端同步失效：不同雲端硬碟對 symlink 的處理不一定符合預期。跨機器要實測。

---

## 建議遷移順序

第一天只做這三件事：

1. 讓專案同時有 `CLAUDE.md` 與 `AGENTS.md`
2. 把 1 到 3 個最常用 skill 放到 Codex 掃描位置
3. 轉換 1 個最常用 MCP server 並測試成功

第二階段再做：

1. 整理全域規則
2. 整理長期記憶
3. 補齊其他 MCP server
4. 把常用 slash command 改成 skill 或 prompt 範本

第三階段才做：

1. hooks 遷移
2. subagents 遷移
3. plugin 化
4. 每週或每月的工具瘦身與記憶盤點

---

## 參考文件

- [OpenAI Codex：Custom instructions with `AGENTS.md`](https://developers.openai.com/codex/guides/agents-md)
- [OpenAI Codex：Configuration Reference](https://developers.openai.com/codex/config-reference)
- [OpenAI Codex：Agent Skills](https://developers.openai.com/codex/skills)
- [OpenAI Codex：MCP](https://developers.openai.com/codex/mcp)
- [OpenAI Codex：Commands](https://developers.openai.com/codex/app/commands)
- [OpenAI Codex：Hooks](https://developers.openai.com/codex/hooks)
- [OpenAI Codex：Subagents](https://developers.openai.com/codex/subagents)
- [Anthropic Claude Code：Memory](https://docs.anthropic.com/zh-TW/docs/claude-code/memory)
- [Anthropic Claude Code：Settings](https://docs.anthropic.com/en/docs/claude-code/settings)
- [Anthropic Claude Code：Slash commands](https://docs.anthropic.com/en/docs/claude-code/slash-commands)
- [Anthropic Claude Code：Hooks](https://docs.anthropic.com/en/docs/claude-code/hooks)
