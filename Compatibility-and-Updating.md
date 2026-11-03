# Compatibility and Updating

## Target environment

CobbleGacha Expanded 2.1.0-alpha.59 targets **Minecraft 1.21.1** and the Cobblemon 1.8-era environment used by the release builds.

The project has also been tested in a NeoForge + Sinytra Connector setup during development, but server owners should still test their own complete modpack because Connector/mod interactions can vary.

## Internal mod ID

The internal mod ID remains `cobbleserverutils` for compatibility with existing saved/configured data.

## Updating from 1.8 / older Expanded builds

Always back up the world and configuration before replacing an older build. Install matching client/server versions and keep only one CobbleGacha JAR. Configuration migrates into `config/cobblegacha/`; see [Config and Data Files](Config-and-Data-Files). Existing customized banner pools are preserved; use the preview-first [default repair command](Banner-Reward-Pools) for missing tiers.

## Regional forms

Regional/form delivery received additional handling so selected forms, forced aspects, abilities, and moves are applied more reliably.

## Pokémon previews

Preview rendering was reworked for Cobblemon 1.8 compatibility and safer client rendering.
