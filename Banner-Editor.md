# Banner Editor

Open **Menu → Editor** with an operator account or delegated editor permissions. Changes are validated by the server. See [Permissions and Roles](Permissions-and-Roles).

![Banner selection and calendar](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/editor.gif)

Select a banner on the left, then Edit, Start, Schedule, Duplicate, Stop or Preview. Create Banner starts a new draft. The toolbar provides scheduler, pity, daily rewards, shop, quests, chest loot, item editing and sync status. For player banks, choose **Admin tools → Banks & rankings**.

![Banner editor](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/banner-editor.png)

## Check an existing banner

Start with [Default banners](Default-Banners) to enable a whole set. For one banner, inspect its featured entries, use **Check banner** to look for configuration problems and run the [simulator](Events-and-Simulation#banner-simulator) to sample the odds. A draft still needs a published schedule. To end a running banner early, select it in the calendar and choose **Stop banner**.

![Previewing the chosen animation](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/animation-picker.gif)

## Build a banner

![Edit banner](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/edit-banner.png)

1. Set its name, duration, rate-up multiplier and featured 50/50 rules.
2. Configure perfect IV rules.
3. Choose the **Wish Type** below perfect IVs; its item appearance is displayed.
4. Add compatible Pokémon, companions and items, assign rarity tiers, configure quantities and featured entries.
5. Open [Banner look](Banner-Backgrounds) and frame the full menu background and banner picture separately.
6. Under **Pull animation**, click **Change animation** and select Cosmic Capture, Astral Loom or Card Opening. Preview rarity colours without spending wishes; Apply returns the choice to the draft.
7. Choose **Check banner**, resolve any errors, then **Save banner**. New and duplicated banners start as **Draft**; saving their configuration does not start them. Set availability and timing in [Banner Schedule](Banner-Schedule) when ready. Cancel discards unsaved builder edits.

Card Opening uses single pulls or five-pulls. Cosmic Capture and Astral Loom use single pulls or ten-pulls. The animation choice belongs to the banner, independently of the player's UI preference.

See [Reward Pools](Banner-Reward-Pools), [Pity](Pity-and-Guarantee), [Quests](Quest-System), [Shop Editor](Shop-Editor), [Chest Loot](Chest-Loot-and-Simulator) and [Admin Banks](Rankings-and-Admin-Banks).

## Banner scheduling and automatic rotation

Open **Banner schedule** from the toolbar or Admin Tools. Its Calendar, Rotation and Presets sections provide drag-and-drop scheduling, right-drag resizing, a shared active-banner limit, bulk availability choices and saved lineup previews.

![Week schedule](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/week-schedule.png)

Changes remain local until **Review changes → Publish schedule**. New and copied banners remain Draft until you change their availability. See the [full Banner Schedule guide](Banner-Schedule) for screenshots, move and resize controls, automatic rotation settings and preset instructions.

## Banner customization

Use **Rarity weights / Shop prices** for per-banner odds and rate-up Pokémon Wishprism overrides. Item **Edit** adds quantities and exact hand-copying of custom/modded components. See [Banner customization](Banner-Customization). The editor also links to the [machine directory](Gacha-and-Claw-Machines#operator-controls).
