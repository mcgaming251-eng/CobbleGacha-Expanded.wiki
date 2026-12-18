# Chest Loot and Simulator

Open **Menu → Editor → Chest loot**. Check **Extra loot**, then choose **Add loot rule** for a custom entry or **Add default presets** for a starting set. Review your changes before **Save & apply**. Use **Reload saved** to discard unsaved edits.

Operators can delegate access through [loot.edit](Permissions-and-Roles). Rules add items to newly generated loot; normal chest pools remain intact and filled chests are not refilled.

![Structure chest loot](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/structure-chest-loot.png)

## Configure a rule

1. Add/edit a rule, name it and choose an item. The picker supports **All Items / Gacha Items** and search.
2. Target **All Chests**, or select up to eight exact loaded loot-table IDs.
3. Set chance (0–100%) and minimum/maximum quantity (1–64), then enable the rule.
4. **Use Rule** keeps the draft. Enable **Extra Loot**, then **Save & Apply** and confirm to publish.

Up to 64 rules. Every enabled matching rule rolls independently, once per table generation. Preview Loot shows a local chance/quantity example and never gives items. Save & Apply reloads enabled datapacks and may briefly pause the server.

## Editable starting presets

| Item | Chance | Quantity | Scope |
|---|---:|---:|---|
| Gacha Wish | 2.5% | 1 | All Chests |
| Wishlight | 18% | 1–3 | All Chests |
| Wishprism | 3% | 1 | All Chests |
| Potential Prism | 0.2% | 1 | All Chests |

Most chests gain no extra Gacha item. These are editable starting values; structure density/respawn mods affect economy balance. Delete a preset through Edit → Delete Rule → Confirm, then save. Deletions persist. **Add Default Presets** explicitly restores missing preset IDs without overwriting edited ones. Existing global disabled settings remain disabled on upgrade.

## Chest simulator

Choose **Chest Simulator**, then Random Chest or Choose Chest Type, 27/54 slots, and **Generate / Reroll**.

![Chest simulator](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/chest-simulator.png)

The read-only grid uses a loaded server loot table plus your current draft additions. It gives no items and saves no rules. Random selects uniformly among detected table IDs, not by real-world structure frequency. Current dimension/position and luck zero are used; location conditions and available slots can change the result. Exploration maps/global item functions are omitted in preview only; unsupported codecs report an error.

## Mod and datapack detection

Loaded loot tables refresh on datapack load/reload. Chest-context tables and paths starting `chests/` or containing `/chests/` are detected, including modded dimensions/structures using Minecraft loot tables. Clear the search to inspect all loaded tables; exact unusual IDs can be selected.

This is a loot-table selector, not a geographic structure catalogue. Structures sharing a table share its additions. Mods that directly prefill inventories without loot tables cannot be detected or changed this way.

Config: `config/cobblegacha/chest-loot55.json`. Saves create a backup and reject stale drafts.
