# Wish Bank and Currencies

## Wish Bank

The Wish Bank stores supported gacha currency persistently per player.

Supported deposit behavior:

- **Right-click**: deposit one supported item.
- **Sneak + right-click**: deposit the held stack.

Supported banked items include:

- Gacha Wish
- Wishlight
- Wishprism

When pulling, stored Wishes and carried Wishes can work together. The bank is checked before inventory Wishes.

## Wishlight

Every pull grants **5 Wishlight**.

## Wishprism

Wishprism is granted based on the final awarded rarity:

- Common: 0
- Rare: 5
- Epic: 10
- Ultra: 20
- Legendary: 60

The post-card summary makes the earned currencies visible after the reveal finishes.

![Pull currency summary](media/gifs/08_pull_rewards_summary.gif)

## Standard-banner payout fix

Pull-earned Wishlight/Wishprism are credited into the persistent bank. If saving that bank reward fails, the implementation falls back to item delivery rather than silently losing the reward.

