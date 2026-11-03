# Rankings and Admin Banks

## Public rankings

Open **Wish Collection → Rankings**. Search a name, select a wish type and page/refresh. Rankings count **banked wishes only**; carried inventory is not included. Top-three ranks have medal treatments.

![Public rankings and observed luck statistics](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/alpha59/rankings.gif)

**50/50 Wins** counts genuine random featured/non-featured trials, excluding guarantees and pools with no alternative. **Early Legends** counts Legendary results before half the active hard-pity threshold. With a threshold of 100, pull 49 is early; pull 50 is not.

Stats include sample counts and start from Alpha53. **No Data** means no recorded trials, not zero luck. Old pull history cannot reconstruct these statistics reliably.

## Operator bank management

Open **Banner Editor → Admin Tools** (OP level 2). Search known online/offline players by name or UUID prefix, select a row and choose the currency to manage.

![Operator bank management controls](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/alpha59/admin-banks.gif)

**Set**, **Add**, **Remove** and **Zero Bank** affect only the selected bank currency. Enter an amount and audit reason, review the before/after values, then confirm. Carried items, other banks and pity are unaffected. Offline carried counts are unknown. Edits reject stale balances, repeated action IDs, underflow and values over one billion.

Audit records live under `data/cobblegacha-bank/admin-audit53/` in the active world. A PREPARED record without COMMITTED may indicate an interrupted/failed operation; inspect before reconciling manually.

## Enable or disable the public system

**Admin Tools → Rankings: On/Off** saves immediately. OFF hides public navigation, blocks public bank requests and `/gachabank top`, and clears an open public ranking view. Admin bank search/editing stays available. No balances, history or luck data are removed.

Alpha59 separates the switch confirmation from bank-report loading and prevents old responses reverting a newer state. The setting is stored in `config/cobblegacha/cobblegacha-leaderboard.json`; its revision is maintained automatically.

```text
/gachabank top [GACHA|SOLAR|LUNAR|VERDANT]
/gachabank player <name_or_uuid>    # OP2 / console
```
