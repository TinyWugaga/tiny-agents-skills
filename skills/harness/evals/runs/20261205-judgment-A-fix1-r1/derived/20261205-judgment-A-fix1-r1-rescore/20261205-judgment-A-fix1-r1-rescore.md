# harness run 20261205-judgment-A-fix1-r1-rescore

- 狀態：**FAIL**　證據等級：**contract_evidence**
- Claude Code 版本：2.1.319 (Claude Code)
- 受測 model：—　judge model：—
- 耗時：— 秒　CLI 失敗：— 筆
- session 數：preflight 1／受測 2／judge 2
- 成本 USD：preflight 0.0463608／受測 0.6235／judge 0.3702／合計 1.0401　（null 表示該來源未回報，未以推估補完）

## identity hashes（hash_schema v6）

**derived record**：subject 那半取自來源 run 的紀錄，contract 那半為本次現量。

| domain | sha256 | 量測來源 | 變更後作廢 |
|---|---|---|---|
| `contract_fixtures` | `5e9883c6f66e16f08fd13c83d0b30a1056ffac2e2a2a624bc8994a33d3f0a4b5` | measured_now | contract 判定（judge 實際載入的 assertion 來源） |
| `dispatch_skill` | `f18da19c4345385e63735f5ae2388ea2b8a9b3994d66683b48b16ba7e6802df8` | source_run | 該 skill 的行為證據 |
| `evaluation_context` | `bd19da06680292d2f429a253bb91751e405d7d4d77176b8cb19d4238bae7b70f` | measured_now | contract 判定（judge model／CLI 版本／flags）；保留的 raw trace 可重新評分 |
| `evaluator` | `481c7dd69570e79ce03b300bfe9f1a2dce65c36fcf54e6bf7744eba7794fdd13` | measured_now | routing／contract 判定；保留的 raw trace 可重新評分 |
| `execution_context` | `e7beb6eded81b04fae8bee2076dec7ceeefc5f55f60980aebd3b7fc4cfb9d4e0` | source_run | subject 行為證據（規則檔／settings／model／flags／deny list） |
| `fixtures` | `e36eef5c6a5df477c8454fd2fd3cfa8d3326cb3f92b0cdd336325c804ff0f7dc` | source_run | 對應案例的 observation |
| `judgment_skill` | `9f197701793b4db335a80ba9e26e3f7c61e5f3ee3cfd95e747b66db7bbd5a556` | source_run | 該 skill 的行為證據 |
| `rescore_runner` | `09cb35c7c6513afb34319fa6899f6287de935339e792c902a106dc084a80dd42` | measured_now | — |
| `runner` | `b2b4958ba9aced9828161d7c03990e3aa7eb63706057f06cc2c56610978e04b4` | source_run | subject trace |
| `token_preflight_skill` | `77c6449a3374246cc42d7a6d4ee93b01cb9fbe70c5637aec81cc4decc531431d` | source_run | 該 skill 的行為證據 |

本次 fixtures domain 實際涵蓋的檔案：`.local-eval/judgment-fix1-rescore.json`

### context component hashes

| domain | component | sha256／狀態 |
|---|---|---|
| `evaluation_context` | `descriptor` | `a461b39f82932a94f0a60e53d38f1d75f6e853137ecc90f2b671ef24344f13a8` |
| `execution_context` | `descriptor` | `e378beb1c7982c112a64517c56c3ac5c95a8741068bcb3a44300317a230d5ac5` |
| `execution_context` | `rules` | `165581fbafee0b999c27e5d290a7377c54a36330c337a0ac2acce39ec466836f` |
| `execution_context` | `settings` | `a89ad3df7500f358f5a4f009dd1165bcc0f12316922a2ced6a79f721fb16db04` |

重算方式：`scripts/bundle-hash.sh <mode> <路徑…>`（mode: skill｜evaluator｜runner｜fixtures｜execution-context｜evaluation-context｜schema-version）。
**不同 `hash_schema` 的值不得直接比較。**

## provenance

- run-start 量測：2026-12-05T23:55:39.810555+08:00
- run-end 量測：2026-12-05T23:56:10.610730+08:00
- raw trace manifest：6 個檔案，digest a670914276ed，核對通過

- post-judge manifest：2 個檔案，digest c3828943ce40，核對通過

- **derived record**（重新評分，非原生 run）：來源 `20261205-judgment-A-fix1-r1`（`skills/harness/evals/runs/20261205-judgment-A-fix1-r1/20261205-judgment-A-fix1-r1.json`）；來源 trace digest `a670914276ed`；本次 evaluator `481c7dd69570`、evaluation_context `bd19da066802`

## 逐筆判定

| fixture | 類別 | routing | contract | 觸發 | 說明 |
|---|---|---|---|---|---|
| `judgment__positive-2` | positive | PASS | FAIL | dispatch,judgment |  |
| `judgment__positive-4` | positive | PASS | PASS | judgment |  |
