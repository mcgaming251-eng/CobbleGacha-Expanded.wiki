![Gacha Time! for Minecraft 1.21.1 on Fabric and NeoForge](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/cover.jpg)

**Gacha Time! 1.0** · [Installation and modes](Quick-Start) · [Gameplay gallery](Feature-GIF-Gallery)

Earn wishes from quests, pick a banner and open your first pack. Play with Minecraft items alone, add Pokémon or companions, or bring all three together on one server. **Cobblemon is optional in 1.0.**

> **Upgrading from CobbleGacha Expanded 4.3?** The 1.0 release notes describe this build as an alpha. Back up your world and `config/cobblegacha` first. Test the upgrade on a copy before moving your server. [What changes on upgrade](Quick-Start#upgrading-from-43)

## Find a guide

| Topic | Walkthroughs |
| --- | --- |
| Getting started | [Quick Start](Quick-Start) · [Compatibility + Updating](Compatibility-and-Updating) · [GIF Gallery](Feature-GIF-Gallery) · [FAQ](FAQ) |
| Wishes and rewards | [Gacha + Banners](Gacha-System-and-Banners) · [Wish animations and results](Pull-Cinematic-and-Reward-Cards) · [Card Gallery and rewards](Card-Gallery) · [Constellations](Constellations) · [Pity + Guarantee](Pity-and-Guarantee) · [Wish Bank + Currencies](Wish-Bank-and-Currencies) · [Wish Exchange](Wish-Exchange) · [Potential Prism](Potential-Prism) · [Quest System](Quest-System) · [Daily Rewards](Daily-Rewards) · [Rankings and player banks](Rankings-and-Admin-Banks) |
| Prize arcade | [Gacha + Claw Machines](Gacha-and-Claw-Machines) · [Machine Crafting](Machine-Crafting) |
| Banner management | [Default banner sets](Default-Banners) · [Banner Editor](Banner-Editor) · [Banner Rates, Prices + Items](Banner-Customization) · [Banner Reward Pools](Banner-Reward-Pools) · [Banner look and uploads](Banner-Backgrounds) · [Banner Schedule](Banner-Schedule) · [Events and simulator](Events-and-Simulation) |
| Shops and loot | [Shop Editor](Shop-Editor) · [Pokémon Offer Settings](Pokemon-Shop-Offer-Settings) · [Auto Shop Management](Auto-Shop-Management) · [Chest Loot + Simulator](Chest-Loot-and-Simulator) |
| Server administration | [Admin / Server Guide](Admin-Server-Guide) · [Permissions and roles](Permissions-and-Roles) · [Config + Data](Config-and-Data-Files) · [Web Admin Panel](Web-Admin) · [Network Sync + PostgreSQL](Network-Sync-and-SQL) |
| Reference | [Licensing](Licensing) · [4.0 Update + Media](Release-4.0) · [4.x home and walkthroughs](Legacy-Home) |

## What changed since 4.3?

- **Setup** now controls which items, Pokémon and companions can appear. Changing modes also switches the active quest board. [See the mode rules](Quest-System#quests-for-each-gacha-mode).
- **Wish History** stores up to 500 pulls for each wish type. Filter by rarity to find an earlier drop. [Explore the wish menu](Gacha-System-and-Banners).
- **Banner look** has separate artwork for the menu and the banner tab. [Frame a custom picture](Banner-Backgrounds).
- **Server settings** brings collection rules, backups and the activity log together. [Check staff access](Permissions-and-Roles) before delegating changes.

## Make your first wish

Press **G** or type `/gacha`. Open **Quests** to earn wishes, then pick a live banner. Check its featured rewards, odds and pity counter under **Details** before spending. Waiting for a favourite? Check **Upcoming** and use `/gacharemind` for a reminder.

![Cosmic Capture, Astral Loom and Card Opening in action](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/wishes.gif)

[Install and choose a mode](Quick-Start) · [Compare the three animations](Pull-Cinematic-and-Reward-Cards) · [Wishes and currencies](Wish-Bank-and-Currencies)

## Build your collection

![Browsing unlocked cards and filtering the Card Gallery](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/gallery.gif)

**Card Gallery** keeps track of the Pokémon and companions you win. Filter the gallery, favourite a card or inspect its stats. Open **Rewards** to claim pulls for milestones, including individual legendaries and completed regions. [See what counts toward your collection](Card-Gallery).

[**Constellations**](Constellations) turn duplicate companions into Star Fragments. Spend them to light up to six stars for that companion, each with its own bonus.

![Lighting a companion’s constellation and reviewing the bonuses](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/stars.gif)

[Star Fragments, Universal Stars and revival](Constellations) · [Card eligibility and rewards](Card-Gallery)

## Run your own events

Start with **Server administration → Gacha setup**. Choose a mode, then open **Default banners** to select compatible sets from 97 banners across 22 themes. Use the editor to choose featured rewards and the calendar to schedule a run.

![Selecting a featured banner and planning its schedule](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/editor.gif)

| I want to… | Guide |
| --- | --- |
| Choose banners for my modpack | [Default banner sets](Default-Banners) · [Calendar](Banner-Schedule) |
| Test the odds before going live | [Events and simulator](Events-and-Simulation) |
| Give players ways to earn wishes | [Quest boards](Quest-System) · [Daily rewards](Daily-Rewards) |
| Build a prize arcade | [Crafting recipes](Machine-Crafting) · [Machine setup](Gacha-and-Claw-Machines) |
| Give staff access to just one editor | [Permissions](Permissions-and-Roles) |
| Manage multiple servers | [Web panel](Web-Admin) · [Shared wallets](Network-Sync-and-SQL) |

## Build a prize arcade

Choose from ten gacha machines and ten claw machines. A player can stock a cabinet and collect payments, or an operator can set up a server prize pool. In the Prize Arcade, check the cost, odds and stock before you play.

![Comparing machines in a working arcade](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/arcade.gif)

[Craft and recolour a cabinet](Machine-Crafting) · [Configure payment, stock and restocking](Gacha-and-Claw-Machines) · [Manage machines as an operator](Gacha-and-Claw-Machines#operator-controls)

## Set prices and protect player stock

- **Banner rewards** · Adjust [rarity weights and featured prices](Banner-Customization), copy modded items from your hand and review [automatic shop offers](Auto-Shop-Management).
- **Machines** · Set payment tokens, prize weights and restock intervals separately for each cabinet. A configuration copy should never duplicate stock or collected payments. Use the [machine directory](Gacha-and-Claw-Machines#operator-controls) to locate or disable a cabinet.
- **Networks** · Back up world data as well as [configuration files](Config-and-Data-Files). The [web panel](Web-Admin) and [shared wallets](Network-Sync-and-SQL) are optional.

## Plan a server event

For a weekend banner, place it on the [calendar](Banner-Schedule), drag its right edge with the right mouse button to adjust the duration and review the schedule before publishing. For a recurring event with its own quests and shop, use [event bundles](Events-and-Simulation). Grant the relevant [staff permissions](Permissions-and-Roles) before handing control to a moderator.

![Moving a scheduled banner](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/schedule42/move-banner.gif)

The recordings use a demonstration world. Rewards, balances and odds vary by server. Older walkthroughs show the controls from the version in which they were recorded.
