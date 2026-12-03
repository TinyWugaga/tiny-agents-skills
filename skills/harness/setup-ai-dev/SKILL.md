---
name: setup-ai-dev
description: >-
  設定 Claude Code 各工作情境使用的 model 與 reasoning effort,寫成常駐規則
  `~/.claude/rules/ai-dev-models.md`,供主對話與 dispatch 讀取。
  用於使用者輸入 /setup-ai-dev、要求重設模型配置或 budget,或 model 更新後重跑配置。
  不用於單次詢問某個任務該用哪個 model(那走 dispatch),也不修改其他 rules 檔。
  預期輸入:使用者選的 budget 與個別情境的調整。
  預期產出:寫入前的 diff,以及使用者確認後的 ai-dev-models.md。
disable-model-invocation: true
---

# setup-ai-dev

寫入 `~/.claude/rules/ai-dev-models.md`:依工作情境指定 model alias 與 effort 的常駐規則。
dispatch 派工時讀它,主對話直接選 model 時也以它為準。本 skill 只寫這一個檔案。

alias、各 model 支援的 effort 級別與預設值都會過期。執行前重查官方文件
<https://code.claude.com/docs/en/model-config> 與
<https://code.claude.com/docs/en/sub-agents>(Choose a model 一節);查不到時停下說明,
不用記憶補值。

## 情境與預設值

| key | 情境 | 預設值(budget large) |
|---|---|---|
| `daily` | 主對話日常:實作、重構、review | `opus medium` |
| `patterned` | 模式已定的批次修改、已想清楚只是要打字 | `opus low` |
| `hard` | 架構、難 bug、第二意見 | `opus xhigh` |
| `scoped` | 定義清楚的獨立子任務(subagent) | `sonnet high` |
| `scan` | 大範圍機械掃描、批次套用(subagent) | `haiku low` |

值一律是「alias + effort」。alias 只用 `haiku`、`sonnet`、`opus`、`fable`,
因為 `Agent` tool 的 `model` 參數只收 alias;寫完整 model ID 會讓 dispatch 無法直接派工。
`fable` 不放進預設:依方案可能改扣 usage credits,只在偵測到可用時列為 `hard` 的選項。

## 步驟

### 1. 偵測可用 model

依序採用這些來源,合併成「偵測集合」:

- 本 session `Agent` tool 的 `model` 參數列舉值。
- `~/.claude/settings.json` 與可讀的 managed settings 中的 `availableModels`,以及 effort 上限。
- 使用者貼上的 `/model` 畫面。

每個 alias 可用的 effort 級別依官方 effort 表,再扣掉設定中的上限。
偵測集合是空的時,請使用者貼 `/model` 畫面;不寫入未確認的 alias。

### 2. 讀現況

- 檔案不存在:從預設值開始。
- 檔案存在且 `# schema: 1`:讀 `# budget` 與各 key 的值。先把預設值套上檔頭記錄的 budget
  (步驟 3 的降階規則),值與這組結果不同的 key 才是使用者自訂,保留。
  不在上表的 key 移除,並在步驟 4 列出。
- 沒有 `# schema` 行,或 schema 不是 `1`:停下,說明差異,請使用者選擇覆寫或中止。

### 3. 選 budget

用 AskUserQuestion 問,三個選項,並註明目前的 budget:

- `large — 預設 effort`
- `medium — 每個情境降一階`
- `small — 每個情境降兩階`

階梯是 `xhigh > high > medium > low`,降到 `low` 為止。budget 只作用在採預設值的 key;
自訂的 key 保留原值,在步驟 4 標為「自訂」。降階後的 effort 不在該 model 支援範圍時,
改用支援級別中不超過目標的最高一個;找不到就標為「需要選擇」。
不自動寫入 `max`,只有使用者在步驟 4 明確選擇時才寫。

### 4. 確認

列出每個 key 的情境、值與來源(預設、自訂、需要選擇),以及步驟 2 移除的 key。
用 AskUserQuestion 問「全部接受」或「調整指定情境」。調整的選項只列偵測集合內的 alias
與其可用的 effort。

### 5. 驗證

寫入前逐一確認:alias 在偵測集合內、effort 在該 model 可用級別內、沒有「需要選擇」。
任一項不符就回到步驟 4。

### 6. 寫入

先顯示與現有檔案的 diff;檔案不存在時顯示全文。使用者同意後整檔覆寫,不同意就結束,
不留下部分寫入。重跑時輸入相同,除日期行外產出相同。格式:

```text
# ai-dev-models:依工作情境選 model 與 effort。由 /setup-ai-dev 產生,重跑會覆寫整檔。
# schema: 1
# budget: large
# generated: <YYYY-MM-DD>
# facts-checked: <YYYY-MM-DD> https://code.claude.com/docs/en/model-config
# 用法:派 subagent 時 alias 填 Agent tool 的 model、effort 填 effort;主對話用 /model 與 /effort。
# 使用者在對話中明確指定 model 或 effort 時,以使用者為準。刪掉一行 = 該情境回到 dispatch 的預設取向。
daily: opus medium      # 主對話日常:實作、重構、review
patterned: opus low     # 模式已定的批次修改
hard: opus xhigh        # 架構、難 bug、第二意見
scoped: sonnet high     # 定義清楚的獨立子任務(subagent)
scan: haiku low         # 大範圍機械掃描、批次套用(subagent)
```

### 7. 回報

說明檔案已寫入、新 session 才會載入。提醒下列情況重跑本 skill:`/model` 出現新版本、
alias 解析的 model 改變,或規範 canary 與 baseline 出現差異。
