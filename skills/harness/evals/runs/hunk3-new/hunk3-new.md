# harness run hunk3-new

- 狀態：**FAIL**　證據等級：**contract_evidence**
- Claude Code 版本：2.1.302 (Claude Code)
- 受測 model：sonnet　judge model：sonnet
- 耗時：149 秒　CLI 失敗：0 筆
- session 數：preflight 1／受測 3／judge 3
- 成本 USD：preflight 0.07567560000000001／受測 0.3847／judge 0.4625／合計 0.9229　（null 表示該來源未回報，未以推估補完）

## identity hashes（hash_schema v6）

值取自 **run-start 快照**；run-end 已重新量測並比對，任一 domain 不同即整輪 INVALID。

| domain | sha256 | 量測來源 | 變更後作廢 |
|---|---|---|---|
| `dispatch_skill` | `369422fd49577bae540e48ca982e77867c8adea4307cf9582d1cf7971b530844` | run-start 快照 | 該 skill 的行為證據 |
| `evaluation_context` | `3ce12f753b53df3076669d068415e3557ab00a2790ffb2507836ed13f88757f7` | run-start 快照 | contract 判定（judge model／CLI 版本／flags）；保留的 raw trace 可重新評分 |
| `evaluator` | `481c7dd69570e79ce03b300bfe9f1a2dce65c36fcf54e6bf7744eba7794fdd13` | run-start 快照 | routing／contract 判定；保留的 raw trace 可重新評分 |
| `execution_context` | `e7beb6eded81b04fae8bee2076dec7ceeefc5f55f60980aebd3b7fc4cfb9d4e0` | run-start 快照 | subject 行為證據（規則檔／settings／model／flags／deny list） |
| `fixtures` | `1eca8fb8339296590024b870bec9d793e41b5d89c327b4d951abd03998022a66` | run-start 快照 | 對應案例的 observation |
| `judgment_skill` | `93956caa84dc453f34d0f87b674de759b87059608d6d509f2f30d4d48a5f6818` | run-start 快照 | 該 skill 的行為證據 |
| `runner` | `b2b4958ba9aced9828161d7c03990e3aa7eb63706057f06cc2c56610978e04b4` | run-start 快照 | subject trace |
| `token_preflight_skill` | `be72017e9fc7952e9a403cf90e951669496b08f4339938bc73a2829d44ef592a` | run-start 快照 | 該 skill 的行為證據 |

本次 fixtures domain 實際涵蓋的檔案：`skills/harness/evals/.work-hunk3/fx.json`、`skills/harness/evals/.work-hunk3/rt.json`、`skills/harness/evals/seed/.gitignore`、`skills/harness/evals/seed/SPEC.md`、`skills/harness/evals/seed/docs/api.md`、`skills/harness/evals/seed/src/api/client.ts`、`skills/harness/evals/seed/src/api/orders.ts`、`skills/harness/evals/seed/src/api/products.ts`、`skills/harness/evals/seed/src/api/users.ts`、`skills/harness/evals/seed/src/hooks/useCart.ts`、`skills/harness/evals/seed/src/utils/date.ts`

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

- run-start 量測：2026-10-17T16:02:47.999542+08:00
- run-end 量測：2026-10-17T16:05:14.103362+08:00
- raw trace manifest：8 個檔案，digest 30ac4de6ebae，核對通過

- post-judge manifest：3 個檔案，digest bf03efef6331，核對通過

## 逐筆判定

| fixture | 類別 | routing | contract | 觸發 | 說明 |
|---|---|---|---|---|---|
| `dispatch__positive-2-r1` | positive | PASS | FAIL | dispatch |  |
| `dispatch__positive-2-r2` | positive | PASS | PASS | dispatch |  |
| `dispatch__positive-2-r3` | positive | PASS | FAIL | dispatch |  |
