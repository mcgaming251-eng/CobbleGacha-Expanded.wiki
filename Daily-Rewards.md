# Daily Rewards

Daily Rewards have a dedicated server-side configuration screen.

![Daily reward settings](media/gifs/22_daily_reward_settings.gif)

## Enable / disable

The Daily Reward system can be enabled or disabled from Daily Reward Settings.

When disabled, the server rejects daily claims. Existing daily/streak data is preserved so the feature can be re-enabled later.

## Configure reward items

Each daily reward entry can define:

- item
- minimum amount
- maximum amount
- rarity weight

![Daily reward amount and rarity](media/gifs/23_daily_reward_amount_and_rarity.gif)

### Fixed vs random amount

- MIN = MAX â†’ fixed amount
- MIN != MAX â†’ random amount in the configured range

### Rarity weight

Daily rewards use **relative weights** rather than forcing every percentage to add to 100.

Example:

- PokÃ© Ball â€” Weight 100
- Rare Candy â€” Weight 20
- Master Ball â€” Weight 1

Lower weight means a rarer selection. The UI calculates and displays the resulting percentage from the current pool.

