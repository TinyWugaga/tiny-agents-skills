# Claude Code 能力事實（dispatch 的易變事實層）

只在 `dispatch` 需要具體的 model 別名、effort 級別、fast mode 計費、巢狀深度或內建 agent
行為時讀本檔。`SKILL.md` 只放決策流程,所有會過期的數值都在這裡。

## 使用規則

本檔分兩欄,**兩欄回答不同的問題,彼此不互相覆蓋**:

| 欄 | 回答什麼 |
|---|---|
| **官方支援** | 平台契約:這個能力存不存在、怎麼運作。來源為官方文件。 |
| **本機觀測** | 當前版本／帳號／組織政策下**實際可不可用**。來源為本機指令與選單。 |

- **當下要執行什麼,依本機觀測;描述平台支援怎麼運作,依官方文件。**
  兩者不一致時**兩邊都保留並標示 scope**,不要用其中一邊蓋掉另一邊。
- **只要某條能力事實會影響當次決策,就在執行前重查。** 無法查證時標為「未驗證」並明說,
  不用訓練記憶補完。
- 查閱日期**只是複查提醒,不構成「還在有效期內就可以直接引用」的授權**。
  官方文件可能在 48 小時內改寫,舊查閱結論不保證仍成立。

---

## 官方支援（來源:code.claude.com，查閱日期 2026-10-17；Agent tool 參數 2026-12-03 重查、Model 別名與 Effort 級別 2026-12-23 重查、獨立 session 2026-12-24 查閱）

### Model 別名

適用 surface:`model` 設定、`/model`、`--model`、subagent frontmatter 的 `model`、
`Agent` tool 的 `model` 參數。
來源:<https://code.claude.com/docs/en/model-config>

| 別名 | 行為 |
|---|---|
| `default` | 清除 model override,回到帳號的 runtime 預設。本身不是別名 |
| `best` | 同 `opus` |
| `fable` | 預設解析到 Fable 5.2(Claude apps gateway 為 Fable 5),給最難、最長時間的任務;依方案可能扣 usage credits |
| `opus` | 最新的 Opus,複雜推理 |
| `sonnet` | 最新的 Sonnet,日常 coding |
| `haiku` | 快速省成本的 Haiku,簡單任務 |
| `sonnet[1m]` / `opus[1m]` | 1M token context window |
| `opusplan` | plan mode 用 `opus`,執行時切 `sonnet` |

`opus` / `sonnet` / `haiku` 在 Anthropic API 上解析為 Opus 5.6 / Sonnet 5.6 / Haiku 5.5(查閱日期 2026-12-23);
Opus 5.6 與 Sonnet 5.6 需 Claude Code v2.1.354 以上。其他 provider 的解析結果可能不同(例如 `haiku` 多為 Haiku 4.5),執行前查官方文件。

### Effort 級別

適用 surface:`/effort`、`--effort`、`CLAUDE_CODE_EFFORT_LEVEL`。
來源:<https://code.claude.com/docs/en/model-config>

| Model | 可用級別 |
|---|---|
| Fable 系列 | `low` `medium` `high` `xhigh` `max` |
| Opus 5.6、Sonnet 5.6、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8、Opus 4.7 | `low` `medium` `high` `xhigh` `max` |
| Opus 4.6、Sonnet 4.6 | `low` `medium` `high` `max` |

- 未列出的 model 不支援 effort。設了不支援的級別會**降到該 model 支援的最高級別**
  (例:`xhigh` 在 Opus 4.6 上以 `high` 執行)。
- **預設 effort 是 `high`**,例外:**Fable 5.2、Opus 5.6、Sonnet 5.6、Opus 5.5、Sonnet 5.5、Haiku 5.5 預設 `medium`**,Opus 4.7 預設 `xhigh`;
  組織若對預設 model 設了 effort,以組織設定為準。
- `low` / `medium` / `high` / `xhigh` 在互動式 session 設定後**跨 session 保留**;
  **`max` 只在當前 session 有效**,除非用 `CLAUDE_CODE_EFFORT_LEVEL` 設定。
- 組織可以對每個 model 設定 effort 上限。

### Agent tool 的 model 與 effort 參數

來源:<https://code.claude.com/docs/en/sub-agents>(Choose a model、Choose an effort level)

- per-invocation 的 `model` 參數**只收 alias**(`sonnet`、`opus`、`haiku`、`fable`),
  不收完整 model ID 或 `inherit`。完整 ID 只能寫在 subagent 定義的 `model` 欄位。
- per-invocation 的 `effort` 參數覆寫 subagent 定義的 `effort`,需 v2.1.292 以上;
  `CLAUDE_CODE_EFFORT_LEVEL` 優先於兩者。
- 沒指定 effort 的 subagent:與主對話同 model 時沿用 session effort;換了 model 就不沿用,
  要明寫。

### Fast mode

適用 surface:CLI 的 `/fast`、`fastMode` 設定、**VS Code extension**、cloud session。
來源:<https://code.claude.com/docs/en/fast-mode>(本節查閱日期 2026-12-23)

- 支援 **Fable 5.2、Opus 5.5(正式提供)與 Opus 5(research preview)**;
  Opus 4.8 的 fast mode 已於 2026-10-30 deprecated、**2026-11-30 移除**,仍以 Opus 4.8 開 fast mode
  會被 API 拒絕。Opus 4.7、Sonnet、Haiku 與其他 model 不支援。
- **Opus 5.6 在 Anthropic API(含訂閱方案)上尚未普遍提供 fast mode**:開啟後 Claude Code 會在可行時改用
  Opus 5.5;手動選 Opus 5.6 則以標準速度執行,即使 `/fast` 顯示 ON。
- Anthropic API 上 v2.1.280 起 fast mode 預設用 Opus 5.5;Fable 5.2 的 fast mode 需 v2.1.321 以上。
- **不是不同的 model**。同樣的 model 換一組偏重速度的 API 設定,官方描述為
  「quality and capabilities stay the same」,最快約 2.5x。
  → **fast mode 不加深也不減弱推理,只影響延遲與成本。**
- 計費 per MTok(input / output):**Fable 5.2 為 $16 / $80**,**Opus 5.5 為 $8 / $40**,
  Opus 5 為 $10 / $50;**跨完整 1M context 為單一費率**。
- **訂閱方案(Pro/Max/Ultra/Team/Enterprise)上,fast mode 只走 usage credits,
  `not included in the subscription rate limits`**,即使方案額度還有剩也直接扣 usage credits。
  需先開啟 usage credits 才能用。
  → **fast mode 不是省額度手段,是額外付費買延遲。**
- 一段對話中**第一次**開啟 fast mode 時,要以 fast mode 的未快取價格支付整段既有 context;
  對話越深越貴,所以要開就一開始開。同一對話關掉再開不會重複收費。
- CLI 用 `/fast` 切換;**VS Code extension 跟隨 `fastMode` 設定,並在支援的 model 上
  提供 Toggle fast mode 指令**。Amazon Bedrock、Microsoft Foundry、Claude Platform on AWS 不提供。
- 與 effort 的差別:fast mode = 同品質、低延遲、高成本;降 effort = 少思考、較快、
  複雜任務品質可能下降。兩者可併用。
- Opus 5 的 fast mode 仍是 research preview,功能、定價與供應狀況都可能變動。

### Subagent 巢狀深度

適用 surface:`settings.json` 的 `env`。
來源:<https://code.claude.com/docs/en/sub-agents>

- **平台預設:subagent 可以再派 subagent,上限為主對話以下三層。**
- 用 `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` 調整;設為 `1` 等於停用巢狀。
- 到達深度上限時,Claude Code 會**對 subagent 收回 `Agent` tool**(fork 除外),
  逼它自己做完並回傳一份摘要。

### 內建 agent

來源:<https://code.claude.com/docs/en/sub-agents>

| Agent | Model | 工具範圍 | CLAUDE.md / git status |
|---|---|---|---|
| `Explore` | **繼承主對話**;Claude API 上**以 Opus 封頂** | 唯讀(Write/Edit 被拒) | **跳過** |
| `Plan` | 繼承主對話 | 唯讀(Write/Edit 被拒) | **跳過** |
| `general-purpose` | 繼承主對話 | **subagent 可用的全部工具** | 載入 |

- `Explore` 預設繼承主對話模型。
  → 要讓掃描跑在低成本 model,必須**明寫 `model`**(per-invocation 用 `Agent` tool 的
  `model` 參數,或自建同名 subagent 定義並設 `model: haiku`)。不寫就是用主對話的價格跑掃描。
- Claude API 以外的 provider(Bedrock、Google Cloud Agent Platform、Microsoft Foundry、
  Claude Platform on AWS)沒有 Opus 封頂,直接繼承。
- `Explore` / `Plan` 跳過 CLAUDE.md 與 parent git status 是為了讓研究快而便宜,
  **沒有 frontmatter 可以逐 agent 改掉這個行為**。
  → 派給它們的 prompt 必須自帶專案規則的**檔案路徑**。

### `isolation: worktree`

來源:<https://code.claude.com/docs/en/sub-agents>

- subagent frontmatter 設 `isolation: worktree`,讓它在暫時的 git worktree 執行,
  預設從 default branch 而非 parent session 的 `HEAD` 分出。
- subagent 沒有任何改動時,worktree 自動清理。
- 會把 git 導回主 checkout、或 Claude Code 無法確認留在 worktree 內的指令,一律失敗。

### 獨立 session（背景 session、worktree、跨 session 傳訊）

來源:<https://code.claude.com/docs/en/agent-view>、<https://code.claude.com/docs/en/worktrees>、
<https://code.claude.com/docs/en/cross-session-messaging>(本節查閱日期 2026-12-24)

背景 session 與 agent view 為 **research preview**,指令可能變動。

| 動作 | 指令或工具 |
|---|---|
| 開 session | `claude --bg --name "<名稱>" "<交接內容>"`,印出 short ID;不能與 `-p` 併用。可加 `--model`、`--effort` |
| 查狀態 | `claude agents --json --all`,看 `state`:`working` / `blocked`(等使用者)/ `done` / `failed` / `stopped` |
| 看輸出、接手 | `claude logs <id>`、`claude attach <id>` |
| 送訊息、等完成通知 | `SendMessage`;`notify_when_idle` 在對方閒置或結束時通知一次,限同一台機器,12 小時沒等到就失效 |
| 移除 | `claude rm <id>`,有未 commit 的改動時會保留 worktree;在 agent view 刪除則會連同未 commit 的改動一起移除。有未 push 的 commit 時可能拒絕刪除;手動建立的 worktree 不會跟著移除 |

- `done` 只代表最後一輪跑完,不代表通過驗收。
- **隔離**:在 git repo 內,背景 session 改檔前會移到 `.claude/worktrees/` 下自己的 worktree。
  已在 linked worktree 內啟動、設了 `worktree.bgIsolation: "none"`,或不是 git repo 時不會移。
- **基底**:新 worktree 預設從 **remote 的 default branch** 分出,不是目前的 `HEAD`。
  `worktree.baseRef: "head"` 改用本機 `HEAD`;此設定不能填分支名稱。要指定基底時自己建:

  ```bash
  git worktree add ../<目錄> -b <新分支> <基底 commit 或分支>
  cd ../<目錄> && claude --bg --name "<名稱>" "<交接內容>"
  ```

- worktree 是全新 checkout,沒有依賴與 `.env` 這類 gitignored 檔。`.worktreeinclude` 可自動複製,
  但只對 Claude 建立的 worktree 有效;手動建立的要自行複製。依賴都要另外安裝。
- **背景 session 在 Claude 移入的 worktree 改了程式碼時,預設會自行 commit,有 remote 時還會 push**,
  任務需要時會開 draft PR。手動建立的 worktree 不保證這個行為,要在交接寫明 commit。
  交接或 CLAUDE.md 寫明由使用者處理時,以該指示為準。
- 其他 session 傳來的訊息**不算使用者同意**,不能替對方核准權限提示。
- 背景 session 與互動式 session 吃同一份訂閱用量。它們在本機執行,關機就停。

---

## 本機觀測

| 項目 | 值 | 觀測日期 | 方法 |
|---|---|---|---|
| Claude Code 版本 | `2.1.355` | 2026-12-23 | `claude --version` |
| `claude --bg` 與跨 session 傳訊 | **未驗證** | — | 本機互動式 session,`claude agents`、`/list-agents` |
| `/model` 實際選單 | **未驗證** | — | 需互動式 session |
| `/effort` 實際選單 | **未驗證** | — | 需互動式 session |
| `/fast` 可用性與 usage credits 狀態 | **未驗證** | — | 需互動式 session,`/fast` 或 `/status` |
| 方案與額度 | **未驗證** | — | 需互動式 session,`/usage` |

**未驗證項目不得當成已知事實引用。** 需要據此決策時,請在互動式 session 執行對應指令後
回填本表,並註明觀測日期。

觀測方式:

```bash
claude --version
```

`/model`、`/effort`、`/fast`、`/status`、`/usage` 都是互動式終端面板,只能在互動式
`claude` session 內執行,無法從非互動式 session 或 Bash 取得。
