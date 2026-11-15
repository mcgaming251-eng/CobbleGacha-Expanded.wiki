# Compatibility and Updating

## 4.0 target environment

**Minecraft 1.21.1 · Java 21 · Cobblemon 1.8 release environment.** Choose the Fabric or native NeoForge file matching your installation, and install the dependencies listed for that file. Fabric uses Fabric API and Fabric Language Kotlin; NeoForge uses the matching Cobblemon NeoForge build and Kotlin for Forge. Native NeoForge does not require Sinytra Connector. Keep the two loader installations separate.

Install the **same CobbleGacha version on client and server**, and keep only one CobbleGacha JAR in each mods folder. New machine blocks and networking require the updated client as well as the server.

## Upgrade checklist

1. Back up the world, `config/cobblegacha/`, uploaded backgrounds and any configured SQL database.
2. Stop the server, replace its mod JAR and update clients with the matching loader build.
3. Keep existing configuration and world data. Start the server and review its log before reopening to players.
4. Check one banner pull, bank balance, shop purchase and quest claim. For a shared network, update participating servers consistently and follow the [SQL guide](Network-Sync-and-SQL).

Older configuration migrates into `config/cobblegacha/`. Customized banner pools are preserved; use the preview-first [default repair command](Banner-Reward-Pools) if an older default banner lacks reward tiers. Re-copy custom reward items if an older saved definition omitted functional modded components.

## Commands and saved identity

The internal mod ID remains `cobbleserverutils` to preserve existing item and saved-data identity. Gacha commands remain: `/gacha`, `/gachamenu`, `/gachabanner` and `/gachabank`. Legacy fork utility commands `/home`, `/sethome` and `/rtp` are removed in 4.0; install a separate utility mod if those commands are needed.

Machines belong to their world. Preserve the world save when upgrading; player stock, pending prizes and collected payments are valuables, not disposable configuration. See [Machines](Gacha-and-Claw-Machines) and [Config and Data Files](Config-and-Data-Files).
