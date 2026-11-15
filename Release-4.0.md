# 4.0 — Machines and server management

4.0 brings physical gacha and claw machines to CobbleGacha Expanded, alongside deeper banner/economy controls and optional network administration. Both **Fabric and native NeoForge** target Minecraft 1.21.1 and Java 21.

[Watch/download the edited 4.0 overview](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/overview.mp4) · [All new media](Feature-GIF-Gallery)

## Physical machines

![Animated gacha machine](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/gacha-animation.gif)

![Animated claw machine](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/claw-animation.gif)

Choose from ten themes for each machine type. They have animated capsule/claw mechanisms, scrolling LCD signage, lighting effects and token, motor, drop, ready and collection sounds. Use the new Raspberry Pi Pico Board to craft the base machine, dyes to change its theme and a tripwire hook to convert a gacha machine into a matching claw machine.

[Recipes and theme colours](Machine-Crafting) · [Full machine guide](Gacha-and-Claw-Machines)

## Your machine, your prizes

Use the lower rear vents to open first-time setup. Choose **Admin Mode**, **User Mode** or **Gacha UI Access Mode**. Admin mode generates configured rewards; user mode holds actual deposited items and Pokémon. The two modes share weighted loot editing, exact payment tokens, templates and reward previews. User service access requires a PIN again after the menu is closed.

![Prize Arcade with probabilities and limited-stock badges](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/prize-arcade.gif)

Shift-right-click the front for the scrolling Prize Arcade. It shows available rewards, rates, remaining quantities and Pokémon information. Group identical Pokémon for a combined entry with statistic ranges, or show them individually. Paid machines remain locked until their pending reward is collected.

## Stock and operator controls

![Operator reward supply settings](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/stock-restocking.gif)

Admin rewards can be unlimited or use a configured available quantity, with manual, daily, weekly or monthly restocking. Player machines require real deposits. Each placed machine has separate reward stock and collected payments. Templates and copy actions copy settings, not valuables or PINs.

![Machine directory](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/manager.png)

Operators can inspect known machines, view coordinates and owners, teleport to them, disable one or pause machines globally. Operator-controlled machines are protected against ordinary player breaking. Already-paid rewards remain collectible during a disable.

## Banner and economy controls

![Five editable rarity weights](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/rates.png)

Optional per-banner Common, Rare, Epic, Ultra and Legendary weights accept relative decimal values. Pity and featured guarantees still apply. Automatic Wishprism shop cards retain their default pricing unless an operator adds a banner rarity fallback or individual **rate-up Pokémon** override.

![Rate-up-only Wishprism price overrides](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/prices.png)

The item editor supports quantities and exact hand-copied item components, including persistent components registered by other mods. Auto Shop also supports per-wish offer prices/limits, shared purchase budgets and weekly/monthly wish refresh cycles.

[Banner customization](Banner-Customization) · [Auto Shop](Auto-Shop-Management)

## Optional server tools

The sectioned [Web Admin](Web-Admin) panel supports named accounts, recovery-token access and reviewed settings changes. [PostgreSQL network sync](Network-Sync-and-SQL) shares banks and selected settings/progress between participating Minecraft servers without a proxy add-on. Both systems are optional and disabled until configured.

The wish display can cycle through wish types, and the client FX control offers animated, static and legacy 2D wish rendering. Legacy fork commands `/home`, `/sethome` and `/rtp` have been removed; the gacha commands remain.

## About this media

Captured from the actual 4.0 NeoForge game build on **16 November 2026**. The edited overview and GIFs are silent. Desktop controls and the OS cursor are excluded. Demonstration stock, Pokémon and rates are examples, not default balance recommendations. Earlier player-menu, quest and web-panel captures remain available in the gallery and are labelled by their recording version.
