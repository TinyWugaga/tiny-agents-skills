# harness

**平台專屬 collection——僅供 Claude Code 使用。**

本 collection 是 repo 根 README「跨平台原則」的明確例外。`discipline`、`productivity`
底下的 skill 刻意不寫平台專屬語法與模型名稱;`harness` 底下的 skill 反過來
**必須**談 Claude Code 的具體機制(`Agent` tool、subagent frontmatter、`/model`、`/effort`、
`/fast`、`settings.json` 環境變數、方案額度),因為它處理的就是這個 harness 本身的調度問題。

因此 harness 的 skill **不要**安裝到 Codex、ChatGPT 或其他平台——那裡沒有對應機制,規則會變成
誤導。

| Skill | 職責 | 觸發 |
|---|---|---|
| [`dispatch`](dispatch) | 要不要派 subagent 或另開 session、派給誰、怎麼寫派工單、失敗了怎麼調整能力 | 即將派工、分 session 開發多個功能、選 model／effort、寫派工 prompt |
| [`setup-ai-dev`](setup-ai-dev) | 依工作情境設定 model 與 effort,寫成 `~/.claude/rules/ai-dev-models.md` 供 dispatch 與主對話讀取 | 只能手動觸發(`/setup-ai-dev`),`disable-model-invocation: true` |

## 與 discipline 的分界

`dispatch` 只管**派工調度**。**完成判斷、驗收判準、停損與換路屬於 `judgment`**
(見 [`../discipline`](../discipline)),`dispatch` 不重述也不分叉:

| 情境 | 先觸發 | 後續 |
|---|---|---|
| 準備派 subagent／平行派工 | `dispatch` | 執行派工 |
| 一次做多個功能，考慮分 session 開發 | `dispatch` | 開 session；收回後依 `judgment` 的判準驗收 |
| 直接問 model／effort 配對 | `dispatch` | 依 ai-dev-models 給值;沒有配置時給取向並建議 `/setup-ai-dev` |
| 重設模型配置或 budget | 使用者輸入 `/setup-ai-dev` | 寫入 ai-dev-models,dispatch 下次讀取 |
| 驗收、準備宣告完成 | `judgment` | 需要 fresh context 時才交給 `dispatch` |
| 同一問題兩輪失敗 | `judgment` | 判定要調整能力後才交給 `dispatch` |
| 一般實作 | 都不觸發 | 主對話直接完成 |

`dispatch` 的「驗證交棒」章節只提供 Claude Code 的執行機制(派唯讀探索 agent、
六項輸入怎麼給、版本標記怎麼取),**不產生任何完成條件**。

## 易變事實的處理

`dispatch/references/claude-code-capabilities.md` 是 harness 特有的設計:
所有會過期的平台數值(model 別名、effort 級別、fast mode 計費、巢狀深度、內建 agent 行為)
都集中在該檔,分**「官方支援」**與**「本機觀測」**兩欄,兩欄不互相覆蓋。
`dispatch/references/plan-and-quota.md` 用同一套規則處理**額度與消耗**事實
(跨 surface 共用池、並行倍增、Cowork 的相反預設),同樣分兩欄。
`SKILL.md` 只留決策流程,不內嵌會過期的數字。

這個切法有實證理由:2026-08-24 官方文件寫「fast mode 不支援 VS Code extension」,
08-26 重抓已改為「extension 跟隨 `fastMode` 設定並提供 Toggle 指令」。**48 小時內就變了。**
因此該檔的規則是「會影響當次決策的事實,執行前重查」,而不是任何形式的固定有效期。

## Source of truth

`dispatch/SKILL.md` 與其 `references/` 是 runtime 契約的唯一源頭,只在此 repo 維護。
版本標記工具 [`scripts/bundle-hash.sh`](../../scripts/bundle-hash.sh) 已移到 **repo root**:
放在 skill 的 `scripts/` 下會讓量測工具本身成為 skill identity 的一部分,
改一次工具就作廢一次 skill observation。
其他發佈通路一律從這裡同步,不准分叉。runtime skill 內文不重複安裝方式與 source-of-truth
維護說明。

## 開發、測試與證據

fixture 執行機制、evals 分層、identity domain（hash schema v6）、provenance、重新評分與
證據等級的說明，以及 `evals/` 與其餘 repo 層工具，只在 `develop` 分支：
[develop 的 harness README](https://github.com/TinyWugaga/tiny-agents-skills/blob/develop/skills/harness/README.md)、
[STATUS.md](https://github.com/TinyWugaga/tiny-agents-skills/blob/develop/skills/harness/evals/STATUS.md)、
[KNOWN-ISSUES.md](https://github.com/TinyWugaga/tiny-agents-skills/blob/develop/skills/harness/evals/KNOWN-ISSUES.md)。

本分支保留 [`scripts/bundle-hash.sh`](../../scripts/bundle-hash.sh)，因為
`dispatch/references/templates.md` 仍指示在本 repo 內用它計算 skill hash。
未完成的 KI 與發布 gate 維持原狀；有執行紀錄不代表發布 gate 已通過。

## 安裝

安裝來源是 `main`,安裝內容不含 `evals/`。需要 Node.js 與 npm。**只裝 `--agent claude-code`，並加 `--copy`**：

```bash
npx skills@latest add TinyWugaga/tiny-agents-skills \
  --skill dispatch setup-ai-dev \
  --global \
  --agent claude-code \
  --copy
```

harness 不走 claude.ai 上傳：claude.ai 啟用的 skill 也會出現在 Claude Chat 與 Cowork，那裡沒有對應機制。
必須加 `--copy`：Symlink 模式會把 canonical copy 放在 `~/.agents/skills/<name>`，而 Codex 直接讀這個目錄，
等於裝給了 Codex。`--copy` 改為替每個 agent 建立獨立副本，不經過 `~/.agents/skills`。安裝後驗證：

```bash
npx skills@latest list --global --agent claude-code
ls ~/.agents/skills   # 不應出現 dispatch、setup-ai-dev
```

先前用 Symlink 裝過 dispatch 的話，`~/.agents/skills/dispatch` 會被 Codex 讀到。先用
`npx skills@latest remove dispatch --global` 從所有 agent 移除，再用上面的指令重裝。

`main` 更新後，用同一個 `add` 指令重裝。不用 `npx skills update`：它沒有 `--agent` 選項，
文件也沒說明它會裝回哪些 agent。

不要用 `sudo npm` 或 `sudo npx`。

runtime canonical name 固定為裸名稱 `dispatch`,不會出現 `harness:dispatch`、`harness/dispatch`
這類 namespace 前綴形式。
