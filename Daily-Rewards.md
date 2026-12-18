# Daily Rewards

Open **Daily reward** from the menu, claim the available reward and continue. A timer means the next claim is pending. Daily quests have a separate [claim and reset schedule](Quest-System).

![Claiming a daily reward](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/daily-claim.gif)

![Current daily reward configuration](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/alpha59/daily-rewards.gif)


Daily Rewards have a dedicated server-side configuration screen.

## Enable / disable

The Daily Reward system can be enabled or disabled from Daily Reward Settings.

When disabled, the server rejects daily claims. Existing daily/streak data is preserved so the feature can be re-enabled later.

## Configure reward items

The settings screen shown above exposes amount ranges and relative weights directly on each reward row. Each daily reward entry can define:

- item
- minimum amount
- maximum amount
- rarity weight

### Fixed vs random amount

- MIN = MAX → fixed amount
- MIN != MAX → random amount in the configured range

### Rarity weight

Daily rewards use **relative weights** rather than forcing every percentage to add to 100.

Example:

- Poké Ball — Weight 100
- Rare Candy — Weight 20
- Master Ball — Weight 1

Lower weight means a rarer selection. The UI calculates and displays the resulting percentage from the current pool.
