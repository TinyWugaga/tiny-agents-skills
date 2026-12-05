# discipline

任務執行紀律。目前只有 `judgment` 一個 standalone skill,保持 self-contained runtime 契約:

| Skill | 職責 | 觸發 |
|---|---|---|
| [`judgment`](judgment) | 升級 / 完成 / 停損 / 換路 / 品質底線的判準 | 宣告完成前、同一問題重試失敗後 |

`judgment` 處理執行中的升級、完成、暫停、換路與驗收決策。

`token-preflight` 已退役(2026-12-05,ai-dev-tools 決策 #5),改由全域規則「大型任務先給分階段計畫」取代,`main` 不再提供。

## verifier(內部參照,非獨立 skill)

`judgment/references/verifier.md` 是驗收員規則:逐條 PASS / FAIL / UNVERIFIABLE + 證據,只
判定不修復。它不是獨立可觸發的 skill 或 agent,只在 judgment 的 fresh-context 驗收段落
被載入,由 judgment 依當前環境能力(可派發 subagent、只能單一 context、或請使用者開新對話)
決定怎麼用它。不對外單獨部署,不出現在任何平台的 skill 清單裡。

## 開發、測試與證據

兩份 `evals/fixtures.json` 與其 schema 說明只在 `develop` 分支,見
[develop 的 discipline README](https://github.com/TinyWugaga/tiny-agents-skills/blob/develop/skills/discipline/README.md)。

`judgment` 的 Batch 23b 修正(含 KI-02／14／15／21 等;完整範圍以 `develop` 的 STATUS／KNOWN-ISSUES 為準)已暫停:已完成的語意驗收不重開,但行為重跑
證據仍為零,這部分行為尚未完成驗收。安裝內容來自 `main` 不代表已驗收或已發布。

## Source of truth

`judgment/SKILL.md` 是 runtime 契約的唯一源頭;
`judgment/references/verifier.md` 是驗收規則的唯一源頭。這些檔案只在此 repo 維護,其他發佈通路
(Claude、Codex、ChatGPT 的 skill 上傳等)一律從這裡同步,不准分叉。

runtime skill 內文不重複安裝方式、canonical name 或 source-of-truth 維護說明。
實際部署方式見下。

## 安裝與更新

`judgment/` 是一個完整、獨立的 skill 資料夾(`SKILL.md` + `references/`);安裝內容不含 `evals/`。安裝這個資料夾,不要安裝外層 `discipline/`,也不要把
`judgment/references/verifier.md` 當成獨立 skill 安裝。

### Codex 與 Claude Code

需要 Node.js 與 npm。先確認 CLI 能從 repository 找到兩個 skills:

```bash
npx skills@latest add TinyWugaga/tiny-agents-skills --list
```

全域安裝到 Codex 與 Claude Code(先前裝過 `token-preflight` 的話,用 `npx skills@latest remove token-preflight --global` 移除):

```bash
npx skills@latest add TinyWugaga/tiny-agents-skills \
  --skill judgment \
  --global \
  --agent codex \
  --agent claude-code
```

互動選項選 `Symlink`,讓兩個 agent 共用 `npx skills` 管理的 canonical copy;不要加
`--copy`。安裝後驗證:

```bash
npx skills@latest list --global --agent codex
npx skills@latest list --global --agent claude-code
```

repository 的 `main` 更新後,同步已安裝版本:

```bash
npx skills@latest update judgment --global
```

不要用 `sudo npm` 或 `sudo npx`;如果 npm
回報 cache 內有 root-owned files,先修正 npm cache 的擁有者再重試。

### Claude Cowork 與 Claude Chat

`npx skills` 只安裝本機 agent,不能寫入 Claude 帳號的 Skills。打包 judgment:

```bash
cd skills/discipline
zip -r /tmp/judgment.zip judgment -x '*/.DS_Store'
```

到 `Customize > Skills`,選 `+` > `Create skill` > `Upload a skill`,上傳 ZIP 並啟用;帳號裡若還有 token-preflight,停用或刪除。
更新時重新打包並上傳新版。`judgment.zip` 已包含 verifier 規則,不需要另一個 ZIP。

### ChatGPT

`npx skills` 不安裝 ChatGPT Chat / Work 帳號層級的 skill。ChatGPT Desktop 的 Codex session
使用前述 `--agent codex` 安裝;其他 session 是否能使用 standalone skill,以該產品當下提供的
Skills UI 為準。

不論在哪個平台,runtime canonical name 都固定是裸名稱 `judgment`,
不會出現 `discipline:*`、`discipline/*` 或其他 namespace 前綴形式。
