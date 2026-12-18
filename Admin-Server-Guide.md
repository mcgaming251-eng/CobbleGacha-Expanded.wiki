# Admin / Server Guide

## Start here in 1.0

Choose **Menu → Editor → Admin tools** to open **Server administration**. Use the editor toolbar for individual settings such as pity, quests and chest loot.

![Server administration](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/server-administration.png)

Open **Server administration → Gacha setup**. Choose which rewards your server supports before configuring the [default banner sets](Default-Banners) and [quest boards](Quest-System#quests-for-each-gacha-mode). Use [Check banner and the editor](Banner-Editor) before publishing, then [simulate pulls](Events-and-Simulation#banner-simulator).

![Choosing Mixed mode and checking installed integrations](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/gacha-setup.gif)

## Review server activity

Open **Server administration → Activity log**. Narrow the list to the relevant player or action and compare the time and details with the reported change. To investigate a missing reward, check [Wish History](Gacha-System-and-Banners) first. The log is a record of activity, not a rollback button.

![Reading and filtering the server activity log](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/activity-log.gif)

Grant `cobblegacha.logs.view` for log access. Use `cobblegacha.settings.manage` for server settings. See [permission examples](Permissions-and-Roles). Back up the world and configuration before restoring data.

## Operator tools

Open **Server settings** for announcements, limits, storage, **Back up now** and [Card collection](Card-Gallery). For Potential Prisms, Star Fragments and revival costs, return to the **Banner editor** toolbar and choose **Item editor**.

![Item demo](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/item-demo.gif)

Use an operator account, or assign moderators only the management permissions they need. See [Permissions and Roles](Permissions-and-Roles) for role assignment commands, the permission-node reference and LuckPerms examples. Server-side checks protect configuration and bank mutations, including already-open editor sessions.

**Optional services** · [Web Admin Panel](Web-Admin) and [Network Sync / PostgreSQL](Network-Sync-and-SQL), with setup examples. These are opt-in dedicated-server features. The redesigned web panel includes reviewed settings forms and a separate **Accounts** section directly below **Network** for server-local username/password administration.

![Server settings](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/server-settings.png)

## Setup order

1. Back up the world and `config/cobblegacha/`.
2. Configure [banners and reward pools](Banner-Editor), including Epic/Ultra tiers, wish type, artwork and animation.
3. Set [Global or Wish Type pity](Pity-and-Guarantee), and choose whether alternate wishes are enabled.
4. Configure [quests, schedules and rewards](Quest-System).
5. Plan [banner availability, rotation and saved schedules](Banner-Schedule), then review and publish the lineup.
6. Set [shop offers](Shop-Editor) and [automatic shop management](Auto-Shop-Management).
7. Review [chest-loot defaults and simulate structure chests](Chest-Loot-and-Simulator).
8. Choose whether [public rankings](Rankings-and-Admin-Banks) are enabled. Admin bank lookup remains available when public rankings are disabled.
9. Test a non-op account: single/multi pulls, pity crossings, guarantees, claim/reconnect persistence, stock limits, regional forms and storage-full refunds.

## Player economy tools

![Player banks](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/player-banks.png)

Search known players by name/UUID. Inspect seven stored currency banks; Set, Add, Remove or Zero a selected balance with a reason and reviewed confirmation. Currency changes are audited. Carried items are separate; offline inventory is not treated as a known current total.

Detailed guides: [Rankings and Admin Banks](Rankings-and-Admin-Banks), [Config and Data Files](Config-and-Data-Files), [Compatibility and Updating](Compatibility-and-Updating).
