# Admin / Server Guide

Use an operator account, or on **4.0.3 and later**, assign moderators only the management permissions they need. See [Permissions and Roles](Permissions-and-Roles) for role assignment commands, the permission-node reference and LuckPerms examples. Server-side checks protect configuration and bank mutations, including already-open editor sessions.

**3.1 preview additions:** [Web Admin Panel](Web-Admin) and [Network Sync / PostgreSQL](Network-Sync-and-SQL), including setup examples and current screenshots/GIFs. These are opt-in dedicated-server features. The redesigned web panel includes reviewed settings forms and a separate **Accounts** section directly below **Network** for server-local username/password administration.

![Current administrator tools](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/alpha59/banner-editor.gif)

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

![Search players and manage bank balances](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/alpha59/admin-banks.gif)

Search known players by name/UUID. Inspect seven stored currency banks; Set, Add, Remove or Zero a selected balance with a reason and reviewed confirmation. Currency changes are audited. Carried items are separate; offline inventory is not treated as a known current total.

Detailed guides: [Rankings and Admin Banks](Rankings-and-Admin-Banks), [Config and Data Files](Config-and-Data-Files), [Compatibility and Updating](Compatibility-and-Updating).
