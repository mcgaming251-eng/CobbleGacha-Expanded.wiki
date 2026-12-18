# Compatibility and Updating

Use **Minecraft Java 1.21.1** and **Java 21**. Pick the row for your loader and install the matching files in the `mods` folder on the server and every client. In singleplayer, install them in your game instance.

| Loader and file | Required alongside Gacha Time! | Optional Pokémon support |
| --- | --- | --- |
| Fabric — `Gacha-Time-Fabric-1.0.jar` | Fabric API and Fabric Language Kotlin 1.13.6+ | Cobblemon 1.7.3 through 1.8 |
| NeoForge — `Gacha-Time-neoforge-1.0.jar` | NeoForge 21.1.265+ and Kotlin for Forge 5.10+ | Cobblemon 1.8 |

Native NeoForge needs no Sinytra Connector. Keep the loaders separate and only one Gacha Time! jar per instance. CobbleGacha Expanded 4.3 requires Cobblemon. Gacha Time! 1.0 makes it optional.

**Before moving a 4.3 world**, read the [first-start changes](Quick-Start#upgrading-from-43). Rehearse the upgrade on a separate copy, including a separate database if using shared wallets. Check the mode, quest board, active schedules and animation choices after startup.

## Upgrade checklist

1. Back up the world, `config/cobblegacha/`, uploaded backgrounds and any configured SQL database.
2. Stop the server, replace its mod JAR and update clients with the matching loader build.
3. Keep existing configuration and world data. Start the server and review its log before reopening to players.
4. Check one banner pull, bank balance, shop purchase and quest claim. For a shared network, update participating servers consistently and follow the [SQL guide](Network-Sync-and-SQL).

Older configuration migrates into `config/cobblegacha/`. Customized banner pools are preserved; use the preview-first [default repair command](Banner-Reward-Pools) if an older default banner lacks reward tiers. Re-copy custom reward items if an older saved definition omitted functional modded components.

## Commands and saved identity

The internal mod ID remains `cobbleserverutils` to preserve existing item and saved-data identity. Gacha commands remain: `/gacha`, `/gachamenu`, `/gachabanner` and `/gachabank`. Legacy fork utility commands `/home`, `/sethome` and `/rtp` are removed in 4.0; install a separate utility mod if those commands are needed.

Machines belong to their world. Preserve the world save when upgrading; player stock, pending prizes and collected payments are valuables, not disposable configuration. See [Machines](Gacha-and-Claw-Machines) and [Config and Data Files](Config-and-Data-Files).
