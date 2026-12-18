# Config and Data Files

## Gacha Time! 1.0 data

| Location | Contents |
| --- | --- |
| `config/cobblegacha/collection.json` | Collection eligibility, milestones and rewards |
| World → `data/cobblegacha-collection/` | Per-player cards and progress |
| World → `data/cobblegacha-stars/` | Companion star profiles |
| World → `data/cobblegacha-log/` | Activity records in daily JSONL files dated in UTC |

Back up both the configuration and world. For shared wallets, also follow the [PostgreSQL guide](Network-Sync-and-SQL). The public name changed, but the existing folder names are still used.


## One configuration folder

This mod's settings now live in **`config/cobblegacha/`** on client/server. Existing filenames are retained.

| File | Purpose |
|---|---|
| `permissions.json` | 4.0.3+: server-local Minecraft roles, permission overrides and UUID assignments. [Permissions and Roles](Permissions-and-Roles). |
| `network-sync.json` | 3.1 preview: PostgreSQL connection and selected sync categories; Preview 12 adds `_help`, choices and examples. [Setup guide](Network-Sync-and-SQL). |
| `server-admin.properties` | 3.1 preview: enable the local web panel and select its port. [Web Admin](Web-Admin). |
| `web-admin-users.json` | Server-local web-admin accounts with salted password hashes; manage through **Accounts**. |
| `web-admin-security.jsonl` | Account-change activity, without credentials or hashes. |
| `web-admin-activity.jsonl` | Reviewed web settings changes and reasons. |
| `cobbleserverutils.json` | Main mod settings |
| `cobbleserverutils-banners.properties` | Banners, pools, availability and explicit future schedules |
| `cobbleserverutils-auto-rotation.properties` | Automatic rotation settings and named schedule presets. [Calendar guide](Banner-Schedule). |
| `cobblegacha-shop.json` / `cobblegacha-auto-shop.json` | Custom offers / automatic shop |
| `cobblegacha-daily.json` | Daily login rewards |
| `cobblegacha-quests.json` | Quest definitions, rewards and schedules |
| `wish-pity28.json` | Pity sharing, thresholds and wish mode |
| `cobblegacha-leaderboard.json` | Public rankings enabled state and revision |
| `chest-loot55.json` | Extra chest-loot rules and preset marker |
| `cobblegacha-potential-prism.json` | Potential Prism settings |
| `cobblegacha-ui.properties` | Client UI preference |

Old flat mod config files migrate automatically with their bytes preserved. Existing consolidated files win conflicts; root copies move into `config/cobblegacha/legacy-conflicts/` with unique legacy suffixes. Review those if you need an older value. Other mods' config files stay where their owners expect them.

## World data is separate

Balances, quest progress/claims, history, audit records and uploaded-image libraries remain world save data. They are not shared across worlds merely because global configuration is shared.

With the optional 3.1 PostgreSQL setup, bank records use the database and selected categories can share player progress, settings and uploaded backgrounds. See [Network Sync and PostgreSQL](Network-Sync-and-SQL) before migrating. Inventories/worlds remain local.

- Bank data/audits/luck: active world's `data/cobblegacha-bank/`.
- Uploaded image library/exports: [Banner Backgrounds](Banner-Backgrounds).

## Updating safely

Stop the server, back up the world and `config/cobblegacha/`, install matching client/server versions, keep one mod JAR, then restart and review logs. Do not edit live wallet files or replace customized banner settings wholesale with bundled defaults.

## 4.0 additions

The optional SQL reference/config is `config/cobblegacha/network-sync.json`; web settings use `config/cobblegacha/server-admin.properties`. Follow the [network](Network-Sync-and-SQL) and [web](Web-Admin) guides. Physical machines keep their persistent state in the world; the known-machine directory is `data/cobblegacha-machines.json`. Preserve the world along with config when backing up.
