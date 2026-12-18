# Auto Shop Management

![Auto shop management](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/auto-shop-management.png)

Open **Menu → Editor → Shop editor → Auto shop management** to configure automatic offers for live limited banners.

## Settings

- Automatic banner Pokémon cards: **Enabled / Disabled**
- Automatic banner Pokémon IVs: **Random / Max**
- Force automatic banner Pokémon Shiny: **Enabled / Disabled**
- Automatic banner Pokémon Wishprism price
- Global weekly refresh day: **Monday–Sunday**
- Reset everyone's weekly purchase counts

## Max IV mode

Max mode gives all six IVs a value of **31**.

## Weekly refresh

Default refresh is **Monday at 00:00 UTC**.

Changing the configured refresh day starts a fresh weekly stock cycle so the old and new windows do not overlap awkwardly.

## Manual reset

The manual reset button clears player purchase counts but **does not move the existing refresh timer**.

## Wish purchase rules

Open **Wish purchase rules** in Auto shop management to configure the built-in offers.

Set each built-in wish offer's price and per-player purchase limit. Shared Wishlight and Wishprism wish budgets can cap purchases across wish types, so players cannot multiply a desired cap by switching to another wish. Both an offer limit and its shared budget apply. A limit/budget of **0 means unlimited**.

Choose a **Weekly** or **Monthly** refresh for wish purchases. Monthly resets on the first at 00:00 UTC; weekly uses the selected weekday. Wish refresh controls are separate from the ordinary weekly shop schedule. Changing schedules recounts purchases in the selected window instead of simply clearing them. The manual reset remains an explicit administrative action.

Automatic banner Pokémon cards still require no manual setup. In each banner, optionally override a rate-up Pokémon's Wishprism price or set rarity fallbacks; individual price → banner rarity price → Auto Shop default. [Full instructions](Banner-Customization#rate-up-pokémon-wishprism-prices).
