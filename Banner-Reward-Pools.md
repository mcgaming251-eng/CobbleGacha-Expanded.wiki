# Banner Reward Pools

Banner pools define what a pull can select after the rarity tier has been chosen.

## Pokémon rewards

Pokémon entries can be assigned to rarity pools and can participate in limited-banner featured/rate-up rules.

## Item rewards

Item rewards support quantity ranges.

Allowed editor range:

- minimum: 1
- maximum: 64

Set MIN and MAX to the same value for a fixed quantity.

## Current weighting behavior

The current banner system supports tier rates and featured/rate-up behavior. It does **not** currently expose a separate arbitrary percentage/weight field for every individual pool entry.

## Updated bundled defaults and existing worlds

The bundled limited banners now include explicit Epic and Ultra Pokémon pools, alongside Rare and Legendary entries. Existing customized worlds are not replaced wholesale.

If an older default banner still has missing tiers, run `/gachapools repairdefaults` to preview the repair, then `/gachapools repairdefaults apply` to apply it with a backup. The repair targets known default banners and missing tiers, preserving non-empty customized pools. It does not change rarity odds or turn custom banners into defaults.
