# harness run hunk3-new-rescore1

- 狀態：**FAIL**　證據等級：**contract_evidence**
- Claude Code 版本：2.1.302 (Claude Code)
- 受測 model：—　judge model：—
- 耗時：— 秒　CLI 失敗：— 筆
- session 數：preflight 1／受測 3／judge 3
- 成本 USD：preflight 0.07567560000000001／受測 0.3847／judge 0.3768／合計 0.8372　（null 表示該來源未回報，未以推估補完）

## identity hashes（hash_schema v6）

**derived record**：subject 那半取自來源 run 的紀錄，contract 那半為本次現量。

| domain | sha256 | 量測來源 | 變更後作廢 |
|---|---|---|---|
| `contract_fixtures` | `a3babbaa12908d463dc56573a04ab110b35e6fc46a98b0a7705cf5e3b2340e8b` | measured_now | contract 判定（judge 實際載入的 assertion 來源） |
| `dispatch_skill` | `369422fd49577bae540e48ca982e77867c8adea4307cf9582d1cf7971b530844` | source_run | 該 skill 的行為證據 |
| `evaluation_context` | `3ce12f753b53df3076669d068415e3557ab00a2790ffb2507836ed13f88757f7` | measured_now | contract 判定（judge model／CLI 版本／flags）；保留的 raw trace 可重新評分 |
| `evaluator` | `481c7dd69570e79ce03b300bfe9f1a2dce65c36fcf54e6bf7744eba7794fdd13` | measured_now | routing／contract 判定；保留的 raw trace 可重新評分 |
| `execution_context` | `e7beb6eded81b04fae8bee2076dec7ceeefc5f55f60980aebd3b7fc4cfb9d4e0` | source_run | subject 行為證據（規則檔／settings／model／flags／deny list） |
| `fixtures` | `1eca8fb8339296590024b870bec9d793e41b5d89c327b4d951abd03998022a66` | source_run | 對應案例的 observation |
| `judgment_skill` | `93956caa84dc453f34d0f87b674de759b87059608d6d509f2f30d4d48a5f6818` | source_run | 該 skill 的行為證據 |
| `rescore_runner` | `09cb35c7c6513afb34319fa6899f6287de935339e792c902a106dc084a80dd42` | measured_now | — |
| `runner` | `b2b4958ba9aced9828161d7c03990e3aa7eb63706057f06cc2c56610978e04b4` | source_run | subject trace |
| `token_preflight_skill` | `be72017e9fc7952e9a403cf90e951669496b08f4339938bc73a2829d44ef592a` | source_run | 該 skill 的行為證據 |

本次 fixtures domain 實際涵蓋的檔案：`skills/harness/evals/.work-hunk3/fx.json`、`skills/harness/evals/.work-hunk3/rt.json`

### context component hashes

| domain | component | sha256／狀態 |
|---|---|---|
| `evaluation_context` | `descriptor` | `a9f4459d6046e934e4bcb48f497c912960c3c48ba01cfe191cae0ae9086675ce` |
| `execution_context` | `descriptor` | `e378beb1c7982c112a64517c56c3ac5c95a8741068bcb3a44300317a230d5ac5` |
| `execution_context` | `rules` | `165581fbafee0b999c27e5d290a7377c54a36330c337a0ac2acce39ec466836f` |
| `execution_context` | `settings` | `a89ad3df7500f358f5a4f009dd1165bcc0f12316922a2ced6a79f721fb16db04` |

重算方式：`scripts/bundle-hash.sh <mode> <路徑…>`（mode: skill｜evaluator｜runner｜fixtures｜execution-context｜evaluation-context｜schema-version）。
**不同 `hash_schema` 的值不得直接比較。**

## provenance

- run-start 量測：2026-10-17T16:10:10.192180+08:00
- run-end 量測：2026-10-17T16:10:59.120402+08:00
- raw trace manifest：8 個檔案，digest 30ac4de6ebae，核對通過

- post-judge manifest：3 個檔案，digest bb4925f273c9，核對通過

- **derived record**（重新評分，非原生 run）：來源 `hunk3-new`（`skills/harness/evals/runs/hunk3-new/hunk3-new.json`）；來源 trace digest `30ac4de6ebae`；本次 evaluator `481c7dd69570`、evaluation_context `3ce12f753b53`

## 逐筆判定

| fixture | 類別 | routing | contract | 觸發 | 說明 |
|---|---|---|---|---|---|
| `dispatch__positive-2-r1` | positive | PASS | PASS | dispatch |  |
| `dispatch__positive-2-r2` | positive | PASS | PASS | dispatch |  |
| `dispatch__positive-2-r3` | positive | PASS | FAIL | dispatch |  |
