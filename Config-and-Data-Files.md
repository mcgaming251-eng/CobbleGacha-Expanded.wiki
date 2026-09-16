# Config and Data Files

## Custom Wish Exchange offers

`config/cobblegacha-shop.json`

Stores custom shop offers.

## Auto Shop Management

`config/cobblegacha-auto-shop.json`

Stores automatic-banner shop settings such as enabled state, IV mode, Shiny rule, price, and weekly refresh day.

## Daily Reward Settings

`config/cobblegacha-daily.json`

Stores Daily Reward enabled state and configured reward entries.

## Player bank / wallet data

Persistent per-player bank data stores Wishes, Wishlight, Wishprism, and weekly purchase tracking.

## Backup advice

Before major updates:

1. stop the server
2. back up the world
3. back up `config/`
4. back up the mod's player data folder
5. replace the JAR
6. start once and review the log

