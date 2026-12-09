# productivity

跨平台的日常工作流 skill。目前四個 standalone skill:

| Skill | 職責 | 觸發 |
|---|---|---|
| [`grill-me-to-adr`](grill-me-to-adr) | 先用 3–5 個關鍵問題判斷值不值得做,要做再逐一釐清不可逆決策;產出 ADR(`docs/decisions/`)與過程紀錄(`docs/references/`) | 使用者明確要求被訪談(「拷問我」「壓力測試這個想法／設計」「連續問我到收斂」「grill me」) |
| [`tiny-mode`](tiny-mode) | 補 `CLAUDE.md` 沒寫到的個人工作慣例:驗收、外部 review、前端分段、git 邊界、handoff 格式 | 只能手動觸發(`/tiny-mode`),`disable-model-invocation: true` |
| [`explain-to-ur-boss`](explain-to-ur-boss) | 把技術問題、進度、提案整理成給非技術決策者的一頁式匯報:結論先行、成本／風險／預期成果、查證標籤、口頭版 | 使用者要「跟老闆報告」「寫給主管看」「說服老闆」,或內容要交給不懂技術的人拍板 |
| [`anti-perfectionism`](anti-perfectionism) | 先問目標與最快時程,把任務分成 must/should/could/wont 寫進專案根目錄 `focus.yaml`;可選監督模式,偏離主線或在次要任務花太多時間成本時提醒一次並給建議 | 使用者說「先求有再求好」「幫我排優先順序」「我一直做不完」「幫我盯著不要偏題」,或專案已有 `focus.yaml` 且開啟監督 |

分界:`grill-me-to-adr` 只處理**使用者明確要求的多輪訪談**,產出是 ADR 與過程紀錄而非散文文件。
一次性 review 一份計畫、diff 或文件不觸發;協助撰寫或潤飾文件內容也不觸發,那是文件協作
skill(如各平台內建的 doc-coauthoring)的範圍。與 `judgment` 不重疊:`judgment` 判斷任務
何時算完成、何時該停,`grill-me-to-adr` 只在開工前判斷值不值得做並釐清決策。

## 開發與測試

`grill-me-to-adr/evals/fixtures.json` 與其 schema 說明只在 `develop` 分支,見
[develop 的 productivity README](https://github.com/TinyWugaga/tiny-agents-skills/blob/develop/skills/productivity/README.md)。
安裝內容來自 `main` 不代表已驗收或已發布。

## Source of truth

`grill-me-to-adr/SKILL.md` 是其 runtime 契約的唯一源頭,只在此 repo 維護;其他發佈通路
(Claude、Codex、ChatGPT 的 skill 上傳等)一律從這裡同步,不准分叉。
runtime skill 內文不重複安裝方式、canonical name 或 source-of-truth 維護說明。

## 安裝與更新

`grill-me-to-adr/`、`tiny-mode/`、`explain-to-ur-boss/`、`anti-perfectionism/` 各是一個完整、獨立的 skill 資料夾(`SKILL.md`,`explain-to-ur-boss/`、`anti-perfectionism/` 另含 `assets/`);安裝內容不含 `evals/`。安裝個別資料夾,
不要安裝外層 `productivity/`。

### Claude Code、Claude Cowork 與 Claude Chat：上傳到 claude.ai

這三個平台都用 claude.ai 帳號上傳的版本。claude.ai 已啟用的 skill 會單向同步到同帳號登入的
Claude Code（[changelog](https://claude.com/changelog/claude-code-syncs-skills-and-plugins)，2026-09-17 發布，2026-12-06 查閱）；
同步版在 Claude Code 裡是唯讀的。不要再用 `npx skills` 裝給 Claude Code，否則同一個 skill 會載入兩份。

打包：

```bash
cd skills/productivity
zip -r /tmp/grill-me-to-adr.zip grill-me-to-adr -x '*/.DS_Store'
zip -r /tmp/tiny-mode.zip tiny-mode -x '*/.DS_Store'
zip -r /tmp/explain-to-ur-boss.zip explain-to-ur-boss -x '*/.DS_Store'
zip -r /tmp/anti-perfectionism.zip anti-perfectionism -x '*/.DS_Store'
```

到 `Customize > Skills`，選 `+` > `Create skill` > `Upload a skill`，上傳 ZIP 並啟用。
`main` 更新後重新打包、上傳新版；Claude Code 要等上傳後才會拿到新版，不會因 merge 自動更新。

先前用 `--agent claude-code` 裝過的話，確認 claude.ai 已有新版後，只刪 Claude Code 端的連結
`~/.claude/skills/<name>`；`~/.agents/skills/<name>` 是 Codex 讀的 canonical copy，保留。

### Codex：`npx skills`

需要 Node.js 與 npm。只裝給 Codex：

```bash
npx skills@latest add TinyWugaga/tiny-agents-skills \
  --skill grill-me-to-adr tiny-mode explain-to-ur-boss anti-perfectionism \
  --global \
  --agent codex
```

安裝位置是 `~/.agents/skills/<name>`，Codex 直接讀這個目錄。驗證：

```bash
npx skills@latest list --global --agent codex
```

`main` 更新後，用同一個 `add` 指令重裝。不用 `npx skills update`：它沒有 `--agent` 選項，
文件也沒說明它會裝回哪些 agent，無法確定不會把 Claude Code 的連結裝回來。

`grill-me-to-adr` 由 `grill-me` 改名而來(2026-12-08)。先前裝過 `grill-me` 的話,用
`npx skills@latest remove grill-me --global` 移除,再用上面的指令安裝;claude.ai 上舊的 `grill-me` 也要停用,
否則兩個 skill 會搶同一組觸發詞。

不要用 `sudo npm` 或 `sudo npx`；如果 npm 回報 cache 內有 root-owned files，先修正 npm cache
的擁有者再重試。

### ChatGPT

`npx skills` 不安裝 ChatGPT Chat / Work 帳號層級的 skill。ChatGPT Desktop 的 Codex session
使用前述 `--agent codex` 安裝;其他 session 是否能使用 standalone skill,以該產品當下提供的
Skills UI 為準。

不論在哪個平台,runtime canonical name 都固定是裸名稱 `grill-me-to-adr`,不會出現 `productivity:*`、
`productivity/*` 或其他 namespace 前綴形式。
