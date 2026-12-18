# Getting started with Gacha Time! 1.0

[Wiki home](Home) · [Gameplay gallery](Feature-GIF-Gallery) · [Upgrading from 4.3](#upgrading-from-43)

Use **Minecraft Java 1.21.1** and **Java 21**. Pick the row for your loader and install the matching files in the `mods` folder on the server and every client. In singleplayer, install them in your game instance.

| Download | Required alongside Gacha Time! | Optional Pokémon support |
| --- | --- | --- |
| [Fabric 1.0](https://modrinth.com/mod/gacha-time/version/SPrM3uIo) | Fabric API and Fabric Language Kotlin 1.13.6+ | Cobblemon 1.7.3 through 1.8 |
| [NeoForge 1.0](https://modrinth.com/mod/gacha-time/version/QG50MGng) | NeoForge 21.1.265+ and Kotlin for Forge 5.10+ | Cobblemon 1.8 |

## Choose a mode

Joining a server? Its operator chooses the mode. Setting one up? Open **Server administration → Gacha setup**.

| Mode | Rewards | Card collections |
| --- | --- | --- |
| Items | Minecraft and modded items | None |
| Cobblemon | Pokémon and items | Pokémon |
| Waifu | Companions and items | Companions |
| Mixed | All three | Pokémon and companions |

For companions, install a supported mod for your loader, such as Gacha Odyssey or Touhou Little Maid. WaifuCraft and Evo Waifu Companions are NeoForge-only. Check **Default banners** to see which sets are available.

![An item-only banner running on Fabric](https://raw.githubusercontent.com/mcgaming251-eng/CobbleGacha-Expanded/main/docs/gacha-time/items.gif)

## Your first pull

1. Press **G** or enter `/gacha`. Open **Quests**, complete a task and claim the reward.
2. Select a live banner that accepts your wish type. Open **Details** to check the reward pool and rates.
3. Choose a single wish or the [multi-pull for that banner](Pull-Cinematic-and-Reward-Cards). Use **History** to find a recent result by rarity.
4. In a collection mode, open **Card Gallery → Rewards** to claim any completed milestones.

## Upgrading from 4.3

The 1.0 changelog flags this as an alpha. Upgrading an existing 4.3 server world has not been tested.

1. Stop the server and back up the world and `config/cobblegacha`. Keep your 4.3 files so you can restore the old setup.
2. Test on a copy with the matching 1.0 client and server builds. Existing Cobblemon servers stay in Cobblemon mode.
3. Check your calendar and quest board. First startup adds default banners and quests while preserving edited, deleted and scheduled banner choices.
4. Preview your banners before opening the server. The initial animation assignment can also affect edited banners. Change the animation in the banner editor if needed.

[Return to the wiki](Home) · [4.x guides](Legacy-Guides)
