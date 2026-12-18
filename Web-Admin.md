# Web Admin Panel

**Gacha Time! 1.0 · Minecraft 1.21.1 · Dedicated Fabric and NeoForge servers**

For in-game controls, open [Server administration](Admin-Server-Guide). The setup below covers the separate web panel.

The web panel has separate sections for banners, player banks, economy, quests, pity, Prism, chest loot, network configuration and admin accounts. Changes use the server's validation and a review step. Look at the scope badge: **Shared network** affects participating servers; **This server** stays local.

## Enable the panel and sign in

1. Start the dedicated server once to generate `config/cobblegacha/server-admin.properties`.
2. Stop it, set `web.enabled=true`, and choose `web.port` (default **8765**). Each server on the same host needs a different web port.
3. Set **`COBBLEGACHA_WEB_TOKEN`** in the environment of the process that starts Minecraft. Choose your own long, random secret. Restart the server.
4. Open **`http://127.0.0.1:8765`**, or your configured port. For first setup, select **Use recovery token instead**, enter that token and click **Open workspace**.
5. Create a named login in **Accounts**, directly below **Network** in the sidebar. After that, sign in with your username and password.

```properties
web.enabled=true
web.port=8765
```

There is no default username or password. The recovery token is the value configured in your server launch environment; it is not your Minecraft password or SQL password. The `local-credentials.json` file used by the developer's local test servers is not a file the mod generates for normal installations.

The panel binds to localhost. For a remote server, forward its port with an SSH tunnel, for example `ssh -N -L 8765:127.0.0.1:8765 user@minecraft-host`, then open the same localhost address on your computer. Enabling the panel alone does not enable SQL or cross-server sharing.

## Accounts: create a username and password

1. Sign in using the recovery token or an existing enabled admin account.
2. Select **Accounts** in the sidebar, then expand **Create or update an admin**.
3. Enter an **Account username**: 3–32 letters, numbers, dots, underscores or hyphens. Usernames are stored in lowercase.
4. Enter and confirm a **New password** of 12–128 characters. Leave **Account enabled** checked.
5. Select **Review account**, enter an activity reason and select **Apply changes**.
6. Sign out and use **username and password** sign-in to check your new login.

Existing accounts have **Edit** and **Remove** controls. When editing, leave the password blank to retain it, enter a new one to change it, or turn off **Account enabled** to disable access. Keep at least one enabled account; the panel prevents removing or disabling the last one.

Every enabled account has **full admin access**. Accounts are **local to each server**, even when SQL/network sync is enabled. Create the required accounts on each server separately. Changing or disabling an account revokes its existing sessions; changing your own account signs you out. Sessions also expire after eight hours, and restart/reload requires signing in again.

Passwords are stored as salted PBKDF2-HMAC-SHA256 hashes in `config/cobblegacha/web-admin-users.json`, never as plaintext. Manage them through Accounts rather than typing a password into that JSON file. Account changes are recorded in `web-admin-security.jsonl` without credentials or password hashes. Five failed sign-in attempts from one address in a minute trigger a temporary rate limit.

Keep the recovery token private. It retains full access and can be used if you forget a password. Once an enabled named account exists, the panel can start without the token environment variable; retaining a securely stored recovery token makes recovery easier.

## Find the right section

| Section | Controls |
|---|---|
| **Overview** | Active banners, definition counts, network health and recent settings activity. |
| **Banners** | Find, start and stop limited banners. Permanent banners remain available. |
| **Player banks** | Search known names/UUIDs, review and change seven currency balances, and toggle public rankings. |
| **Shop & economy** | Wish prices, weekly/monthly purchase cycles, per-offer limits, shared wish budgets and custom offers. |
| **Quests** | Definitions, objective types, filters, rewards, wish reward type, schedules and rotation pools. |
| **Pity & wishes** | Global/Wish Type sharing, thresholds, inheritance/overrides and regular-wish-only mode. |
| **Potential Prism** | Upgrade rules, prices, stock and per-player usage limits. |
| **Chest loot** | Extra loot rules, item IDs, amounts, chances and loot-table scopes. The chest simulator remains in-game. |
| **Network** | SQL connection fields and the checklist of 11 sync categories. Restart this server after saving connection/category changes. |
| **Accounts** | Create, edit, disable or remove server-local web-admin logins. |
| **Activity** | Review recent panel settings changes and their reasons. |

## Shop, quests and pity

**Shop & economy** separates built-in **Wish economy** from **Custom offers**. Tune each offer's price and limit, choose weekly/monthly wish refresh and optionally set a shared wish budget per currency. A budget of **0** means unlimited by that budget; individual offer caps still apply.

**Quests** includes duration pools, filters and typed item/Pokémon/wish rewards. The recurring reward balancing tool uses a 30-day/four-week reference month. Changing the budget field alone does not rebalance existing rewards: run the tool, review the draft and save.

**Pity & wishes** lets wish types inherit Global thresholds or use an override. **Regular Wish Only** makes all banners use the regular Gacha Wish and hides alternate wishes from the shop.

## Saving and maintenance

Edit the form, select **Review changes**, check the fields and scope, enter a reason, then **Apply changes**. Stale drafts are rejected if another admin/server changed the same data. Refresh and review again. **Discard edits** restores the loaded settings. **Export JSON** exports the current draft; **Advanced JSON** loads configuration into the same validated form/review flow.

Maintenance has separate reviewed actions for quest progress, quest reward claims, shop purchase limits and Prism usage. These affect all stored players and can permit rewards/purchases again. They retain currency balances. With shared SQL wallets, purchase/Prism resets apply network-wide even when their configuration is local.

## Network configuration and status

Saving Network updates `config/cobblegacha/network-sync.json`; **restart this server** to apply connection/category changes. The PostgreSQL password stays in **`COBBLEGACHA_POSTGRES_PASSWORD`**, in the server launch environment. It is separate from web-admin account passwords.

Open **Sync status** in the top bar to check SQL, the categories enabled on this server and their health. See [Network Sync and PostgreSQL](Network-Sync-and-SQL) for setup, category dependencies and migration examples.

## Troubleshooting sign-in

| Symptom | What to check |
|---|---|
| Token fails in Username/Password fields | Select **Use recovery token instead** and enter it in **Server admin token**. |
| No username/password yet | Use the recovery token once, then create the login in **Accounts**. |
| Username/password incorrect | Confirm the account exists and is enabled on this specific server. Do not use your Minecraft or database password. |
| Session ended after editing an account | Sign in again with the current password; changing the account revokes its sessions. |
| Too many attempts | Wait a minute before retrying. |
| Cannot reach the page | Check the server is running, web access is enabled, the port is correct and the SSH tunnel is active if remote. |

[Archived web panel screenshots](Legacy-Web-Panel)
