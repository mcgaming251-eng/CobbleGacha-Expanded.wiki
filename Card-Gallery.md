# Card Gallery and collection rewards

![Filtering unlocked cards by type](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/gallery.gif)

Open **Card Gallery** to browse the cards available in your server mode. Use the type filters to narrow a long list, mark favourites and inspect individual cards. Open **Rewards**, choose a collection or region and claim completed entries. A card in Wish Results and a claim on the Rewards page are separate steps.

Cards in the Card Gallery stay grey until a player has what they show. Filling the gallery gives pulls, which players claim on its **Rewards** page.

Change everything under **Server administration > Server settings > Card collection**. The settings are kept in `config/cobblegacha/collection.json`.

## What counts

![Card collection settings](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/card-collection-settings.png)

- Every Pokémon and companion won on a banner, also those won before this version as far as the server still knows them.
- **Count other Pokémon** (off at first) also counts Pokémon that were caught, hatched, revived or evolved. Traded ones do not count.
- **Count other companions** (off at first) also counts companions that belong to the player in the world.

The gacha mode decides which collections there are: companions in Waifu mode, Pokémon in Cobblemon mode, both in Mixed mode and none in Item mode.

Cards that no banner gives are left out of the count while only wins count, so every collection can be completed.

## Rewards

![Browsing individual entries for the Kanto collection](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/regional-rewards.gif)

| Collection | Pulls at most | Given at |
| --- | --- | --- |
| Companions | 300 | 10, 25, 50, 75 and 100% |
| Whole Pokédex | 400 | 10, 25, 50, 75 and 100% |
| Legendaries (legendary and mythical Pokémon) | 200 | 2 for each of them |
| Each region, from Kanto to Paldea | 200 | 1 for each of its Pokémon |

- **Scale with cards** makes smaller collections give fewer pulls. Companions give all 300 with every supported companion mod installed. The other species collections give their full amount when all installed species can be had.
- **Legendaries** each have a reward of their own. Once a player has claimed 200 pulls for them, the remaining ones give no more.
- **Regions** work the same way: every Pokémon has a reward of its own, and the limit counts for each region. A legendary gives both rewards.
- **Pulls in all** is the sum of a collection's rewards. Typing a new number spreads it over them.
- Each reward can also give Wishlight, Wishprism and an item.
- The kind of wish can be chosen for each collection.
- A claimed reward stays claimed, also when the settings change.

Each player's cards are in the world folder, in `data/cobblegacha-collection`.

![Reviewing percentage milestones for the companion collection](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/companion-rewards.gif)

**Example:** A legendary from Kanto can count toward the whole Pokédex, its own legendary reward and the Kanto list. Check each section separately. If a card stays grey after a trade, trading does not count even with **Count other Pokémon** enabled.

[Companion stars](Constellations) · [Wish results](Pull-Cinematic-and-Reward-Cards) · [Change modes](Quick-Start#choose-a-mode)
