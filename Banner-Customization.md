# Banner Rarity, Prices and Custom Items

**Menu → Editor → select a banner → Edit**

## Per-banner rarity weights

![Rarity chances](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/rarity-chances.png)

Open **Rarity weights and shop prices** and choose **Rarity chances**. Enable the banner override to set Common, Rare, Epic, Ultra and Legendary weights. Values are relative and can include decimals: weights 70, 20, 7, 2.5 and 0.5 total 100, so the ordinary weighted selection has corresponding percentages. Other totals are normalized automatically. Keep at least one positive weight.

Disabling the override uses the existing server defaults. **Pity and featured guarantees still apply**; a zero ordinary weight does not turn off a guaranteed rarity. A banner also needs suitable rewards in its pools. Save to publish both tuning tabs. Test changes with an isolated banner before applying production economy changes.

## Rate-up Pokémon Wishprism prices

![Featured Pokémon prices](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/featured-pokemon-prices.png)

Automatic shop generation remains automatic. The **Wishprism Pokémon prices** tab only lists that banner's **rate-up Pokémon**, since these generate the automatic shop offers. Short and namespaced species IDs are treated consistently, avoiding duplicate entries.

Price priority is:

1. Individual Pokémon override in that banner.
2. A positive rarity fallback configured in that banner.
3. The existing Auto Shop default price.

Select a listed Pokémon, enter its Wishprism price and choose **Set override**. Remove its override to inherit again. A rarity fallback of **0** uses Auto Shop's default. Save the banner tuning when finished. These controls affect automatically generated rate-up offers, not unrelated manually created shop cards.

## Items with custom or modded components

Choose **Edit** on a banner item. Configure its item definition and minimum/maximum quantity, or use **Copy main hand / Copy off hand** on a functioning item. Equal minimum/maximum quantities give a fixed bundle.

Hand-copying reads the authoritative server stack and preserves persistent components registered by installed mods, rather than only the base item and Custom Model Data. The same component-providing mod must be installed where the reward is decoded and used.

For example, a Mega Showdown custom stone may need both Custom Model Data and its `mega_showdown:registry_type_component` / `mega_showdown:resource_location_component`. A picture looking correct does not prove the functional components exist. Copy the working stone from your hand, apply it and **Save Banner**. Definitions saved by an older build without those components must be copied again; the mod cannot infer missing values from the model number.

Prefer hand-copying when a third-party component's data syntax is unknown. Manually configured components must use the registered component codec and Minecraft 1.21.1 item-component syntax. Vanilla item-ID lookup cannot discover every custom variant hosted on a shared base item.
