# FAQ

## Do I need Cobblemon?
Gacha Time! 1.0 can run in Items mode without it. CobbleGacha Expanded 4.3 still requires it. [Check the loader requirements](Quick-Start).

## Why is a caught Pokémon missing from my cards?
The default collection counts banner wins. See [what counts](Card-Gallery#what-counts) for catches, eggs and trades.

## Where did the Old UI and FX buttons go?
The 1.0 menu uses the settings gear for personal preferences. Set banner artwork in [Banner look](Banner-Backgrounds).

## Can players pull using banked Wishes?
Yes. Stored Wishes can be used together with carried Wishes.

## How do players earn Wishlight and Wishprism?
Every pull grants Wishlight. Rare and higher pulls also grant Wishprism based on final rarity.

## Can the shop automatically show Limited-banner Pokémon?
Yes. Auto Shop Management controls this behavior.

## Can I force automatic shop Pokémon to be Shiny?
Yes.

## Can I make automatic shop Pokémon perfect IV?
Yes. Set automatic-banner IV mode to Max.

## Can I change the weekly reset day?
Yes, Monday through Sunday.

## Can I reset everyone's weekly purchase limits without moving the timer?
Yes.

## Can I configure Daily Reward items and amounts?
Yes. Daily Reward Settings supports item entries, minimum/maximum amounts, and rarity weights.

## Can Daily Rewards be disabled?
Yes.

## Can banner item rewards give more than one item?
Yes. The Banner Editor exposes MIN/MAX item amounts from 1–64.

## Can each individual banner reward have its own arbitrary percentage?
Not currently. The system supports rarity rates and featured/rate-up behavior, but not a separate free-form percentage/weight field for every individual banner-pool entry.

## Can a banner reward execute a command instead of giving the displayed reward?
Not currently.

## Does choosing Cosmic Capture, Astral Loom or Card Opening change pull odds?
No. It is presentation only.

## What happens if Pokémon storage is full during a shop purchase?
The purchase is refunded.

## Is the entire UI fully translatable?
The original/main Gacha UI has language keys, but some newer editor/shop/admin interfaces still contain hardcoded English text.

## Why is the pack multi-pull five instead of ten?
Card Opening has a five-card sequential stack. Cosmic Capture and Astral Loom allow ten-pulls. All three also support single pulls. Set the animation per banner.

## Can I use only regular Gacha Wishes?
Yes. Pity Settings includes regular-only mode. Alternate offers are hidden and banners use regular wishes; stored alternate balances are preserved.

## Where do I convert Wishstone?
Shop → Wishstone Converter. Every enabled wish costs 160 Wishstone.

## Can admins inspect offline player currency?
Yes. [Admin Banks](Rankings-and-Admin-Banks) searches known players, shows stored balances and supports audited changes. Rankings compare bank funds, not carried items.

## Does chest simulation give items or refill existing chests?
No. It is a read-only preview. Rules affect matching loot generation. [Modded chest tables](Chest-Loot-and-Simulator) can be discovered after the server loads them.

## Can the server distribute custom banner images?
Yes. Use the [Background Library](Banner-Backgrounds). The mod persists uploads and regenerates a resource-pack export plus companion datapack. A datapack alone cannot contain client textures.

## Where do I plan banner rotation and save lineups?
On 4.2.5 and later, open **Banner schedule** from the banner editor toolbar or Admin Tools. The [Banner Schedule guide](Banner-Schedule) covers the calendar, left-drag movement, right-drag resizing, automatic settings and reusable preset previews, with images and GIFs.

## Why do All and Ready show the same banners?
In the schedule browser, Ready includes Scheduled and Automatic banners. All adds Drafts. If no matching banners are Draft, both filters correctly return the same list. Check their live counts.

## Does saving a schedule preset make it live?
No. A preset stores a reusable lineup. Choose **Use this schedule** to stage it in the calendar, then **Review changes → Publish schedule** when ready. New and copied banners stay Draft until their availability is changed and published.
