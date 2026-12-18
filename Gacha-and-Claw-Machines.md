# Gacha and Claw Machines

![A row of working gacha machines](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/arcade.gif)

[Craft a cabinet](Machine-Crafting) · [Machine controls](#operator-controls) · [Configure prizes](Banner-Reward-Pools)

**Added in 4.0 · Fabric and NeoForge · Minecraft 1.21.1**

![Twenty themed machines](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/machines-collection.png)

Machines are physical, animated reward dispensers. Ten gacha themes and ten claw themes share the same service system. [Craft a machine](Machine-Crafting), place it with enough room for its full cabinet, and right-click the **lower rear vents** to configure it.

## First-time setup

![Machine mode selection](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/setup.png)

| Mode | Use |
|---|---|
| **Admin Mode** | Operators configure generated item or Pokémon rewards. Editing requires operator permission. Stock may be unlimited or limited. |
| **User Mode** | A player runs a machine stocked with their own items and Pokémon. Set a service PIN; reopening the service menu after closing requires it again. |
| **Gacha UI Access Mode** | Interacting opens the normal Wish Collection menu instead of a separate machine loot table. |

Protect your PIN. An operator has maintenance access. Each machine keeps its own stock, loot configuration and payment collection; neighbouring machines do not share inventory.

## Set the payment

![Payment token selection](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/payment.png)

Open **Payment**. Hold the intended token and choose **Use held item as token**, or find the base item through the item-ID search. Set the quantity charged per play. A payment definition describes what customers must provide; it does not give the owner free items. Exact item components matter, so copy a working custom token when its identity depends on custom data.

For player machines, money/items received from customers appear under **Payments**, showing the actual stored token. Withdraw collected payments there. They are separate from reward stock.

![Collected payments](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/payments.png)

## Build the loot table

![Loot editor](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/service.png)

- **Admin machines:** search for items or create a custom Pokémon. Set the reward quantity and weight. You can also use inventory/PC selections as a starting point without consuming generated admin stock.
- **User machines:** transfer real items from your inventory or Pokémon from your PC. The machine holds these resources until won or withdrawn; selecting a prize does not duplicate it.
- **Weight** is relative: an available entry with weight 2 is twice as likely as an available entry with weight 1. The customer preview displays the resulting chances. Unavailable entries cannot be won.
- Item quantities define the bundle delivered per reward. Supply limits count reward bundles, rather than individual items inside a bundle.

### Pokémon and grouping

![PC transfer interface](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/pokemon.png)

The Pokémon/PC view lets you select and transfer Pokémon. Admins can create a custom Pokémon using the Pokémon editor. Customers can inspect Pokémon information in the prize viewer. Choose individual display for distinct entries, or group matching Pokémon; grouped statistics show ranges where the stored Pokémon differ. Grouping changes presentation, not the actual Pokémon in stock.

## Limited supply and restocking

![Supply controls](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/supply.png)

Select an admin reward and open **Supply**. Switch unlimited supply off, set the available quantity, and choose manual refresh or automatic **Daily**, **Weekly** or **Monthly** restocking.

Automatic boundaries use UTC: daily at midnight, weekly on Monday at midnight and monthly on the first at midnight. The refresh restores the configured supply; it does not accumulate multiple missed cycles. Player machines always need actual deposited resources and cannot generate free stock through restocking.

## Templates and copies

![Template controls](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/templates.png)

Save the current configuration as a template and load it into another appropriate machine. Operators can use shared templates; private templates belong to their creator. A copy/duplicate transfers configuration, **not reward escrow, collected payments, a pending prize or the service PIN**. Restock player machines separately.

## Playing and collecting

1. Shift-right-click the **front** to inspect the Prize Arcade before paying. Scroll through rewards; limited prizes show how many remain. Hover Pokémon for their information.
2. Supply the configured payment and use the front to start the machine.
3. Let its animation finish. Use the machine again to collect the pending reward.

The machine cannot start another paid play while a prize is pending. A global or individual pause stops new plays; it does not confiscate an already-paid reward.

![Scrollable prize view](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/prize-arcade.gif)

## Operator controls

![Known-machine directory](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release40/manager.png)

Open **Machines** in the main editor or the machine service header. The directory lists known admin/player machines with their mode, owner, dimension and coordinates. It offers individual enable/disable and teleport actions, plus a global machine enable switch. Machines in older worlds are discovered as their chunks load; an unvisited machine may not appear yet.

Admin and Gacha UI Access machines require operator permission to break. Withdrawal and pending-prize protections also guard stored valuables. Back up the world before editing persistent machine data outside the game. The machine directory is stored with the world in `data/cobblegacha-machines.json`.

## Sounds

Machine sounds follow Minecraft's **Blocks** volume slider and have subtitles. Token insertion, motor movement, dropping, prize ready and collection have separate cues; there is no constant idle sound loop. GIFs on this wiki are silent.
