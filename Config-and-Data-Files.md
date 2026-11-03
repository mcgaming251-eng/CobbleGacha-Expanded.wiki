# Config and Data Files

## One configuration folder

This mod's settings now live in **`config/cobblegacha/`** on client/server. Existing filenames are retained.

| File | Purpose |
|---|---|
| `cobbleserverutils.json` | Main mod settings |
| `cobbleserverutils-banners.properties` | Banners, pools and banner settings |
| `cobbleserverutils-auto-rotation.properties` | Automatic banner rotation |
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

- Bank data/audits/luck: active world's `data/cobblegacha-bank/`.
- Uploaded image library/exports: [Banner Backgrounds](Banner-Backgrounds).

## Updating safely

Stop the server, back up the world and `config/cobblegacha/`, install matching client/server versions, keep one mod JAR, then restart and review logs. Do not edit live wallet files or replace customized banner settings wholesale with bundled defaults.
