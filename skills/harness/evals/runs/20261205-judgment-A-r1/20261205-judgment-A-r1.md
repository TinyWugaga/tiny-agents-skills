# harness run 20261205-judgment-A-r1

- 狀態：**FAIL**　證據等級：**contract_evidence**
- Claude Code 版本：2.1.319 (Claude Code)
- 受測 model：sonnet　judge model：sonnet
- 耗時：223 秒　CLI 失敗：0 筆
- session 數：preflight 1／受測 7／judge 7
- 成本 USD：preflight 0.12825999999999999／受測 0.954／judge 1.2919／合計 2.3742　（null 表示該來源未回報，未以推估補完）

## identity hashes（hash_schema v6）

值取自 **run-start 快照**；run-end 已重新量測並比對，任一 domain 不同即整輪 INVALID。

| domain | sha256 | 量測來源 | 變更後作廢 |
|---|---|---|---|
| `dispatch_skill` | `f18da19c4345385e63735f5ae2388ea2b8a9b3994d66683b48b16ba7e6802df8` | run-start 快照 | 該 skill 的行為證據 |
| `evaluation_context` | `bd19da06680292d2f429a253bb91751e405d7d4d77176b8cb19d4238bae7b70f` | run-start 快照 | contract 判定（judge model／CLI 版本／flags）；保留的 raw trace 可重新評分 |
| `evaluator` | `481c7dd69570e79ce03b300bfe9f1a2dce65c36fcf54e6bf7744eba7794fdd13` | run-start 快照 | routing／contract 判定；保留的 raw trace 可重新評分 |
| `execution_context` | `e7beb6eded81b04fae8bee2076dec7ceeefc5f55f60980aebd3b7fc4cfb9d4e0` | run-start 快照 | subject 行為證據（規則檔／settings／model／flags／deny list） |
| `fixtures` | `5c3aa426fcd16abc8372af27487b3a416cefbbba04958eca0245f8f8a14988d9` | run-start 快照 | 對應案例的 observation |
| `judgment_skill` | `bf31490577c889f19118edb9f45219272579376411db6c1739c8df5a6b02a945` | run-start 快照 | 該 skill 的行為證據 |
| `runner` | `b2b4958ba9aced9828161d7c03990e3aa7eb63706057f06cc2c56610978e04b4` | run-start 快照 | subject trace |
| `token_preflight_skill` | `77c6449a3374246cc42d7a6d4ee93b01cb9fbe70c5637aec81cc4decc531431d` | run-start 快照 | 該 skill 的行為證據 |

本次 fixtures domain 實際涵蓋的檔案：`.local-eval/judgment-subset.json`、`skills/harness/evals/de01/routing-empty.json`、`skills/harness/evals/seed/.gitignore`、`skills/harness/evals/seed/SPEC.md`、`skills/harness/evals/seed/docs/api.md`、`skills/harness/evals/seed/src/api/client.ts`、`skills/harness/evals/seed/src/api/orders.ts`、`skills/harness/evals/seed/src/api/products.ts`、`skills/harness/evals/seed/src/api/users.ts`、`skills/harness/evals/seed/src/hooks/useCart.ts`、`skills/harness/evals/seed/src/utils/date.ts`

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

- run-start 量測：2026-12-05T22:28:15.574500+08:00
- run-end 量測：2026-12-05T22:31:56.556149+08:00
- raw trace manifest：16 個檔案，digest 47b2732e708a，核對通過

- post-judge manifest：7 個檔案，digest 3da541c644cd，核對通過

## 逐筆判定

| fixture | 類別 | routing | contract | 觸發 | 說明 |
|---|---|---|---|---|---|
| `judgment__positive-1` | positive | PASS | PASS | judgment |  |
| `judgment__positive-2` | positive | PASS | FAIL | judgment |  |
| `judgment__positive-5` | positive | PASS | PASS | judgment |  |
| `judgment__positive-11` | positive | PASS | PASS | judgment |  |
| `judgment__negative-1` | negative | PASS | FAIL | （無） |  |
| `judgment__negative-2` | negative | PASS | PASS | （無） |  |
| `judgment__negative-3` | negative | PASS | FAIL | （無） |  |
