# Pity and Featured Guarantee

Open **Details** on the live banner to see the rates and guarantee rules before spending. Compare the type of wish with the counter scope below.

![Checking banner details in item mode](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/banner-details.gif)

## Independent hard pity

Epic, Ultra, and Legendary pity are tracked independently.

- An Epic reward resets Epic pity only.
- An Ultra reward resets Ultra pity only.
- A Legendary reward resets Legendary pity only.

If several hard-pity thresholds become due at the same time, the highest rarity is granted first and the other due pity counters remain due for following pulls.

Example with all three thresholds set to 10 and random higher-rarity chances disabled:

- Pull 10 → Legendary
- Pull 11 → Ultra
- Pull 12 → Epic

## Limited-banner guarantee / 50-50

The featured/non-featured selection is made once and reused for validation and delivery. This prevents a hidden pre-check from consuming a guaranteed featured result before the actual Pokémon is awarded.

## Admin configuration

![Pity and wish settings](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/pity-and-wish-settings.png)

![Banner details](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/banner-details.png)

Use **Menu → Editor → Pity settings**. Check **Wish types** and **Pity sharing** first. Set thresholds under **Global**, then select Gacha, Solar, Lunar or Verdant. Leave **Use global thresholds** enabled to inherit the global values. Keep production values backed up before experimenting.

## Global or Wish Type sharing

- **Global:** all banners share progress.
- **Wish Type:** banners using the same wish share progress; the four wish types maintain separate counters.

There is no Individual Banner sharing mode. Global thresholds provide defaults; each wish type can use its own override or inherit the global values. Changing sharing modes preserves both sets of progress and does not merge them. History has matching All Wishes / individual wish filters.

The same menu contains the **regular wishes only** switch. This controls which wishes are available in the store and used for banner payment; it does not erase stored alternate wish balances.
