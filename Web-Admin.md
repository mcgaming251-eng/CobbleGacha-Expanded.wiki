# Web Admin Panel

**3.1 admin preview · Dedicated Fabric and NeoForge servers**

Manage limited banners, inspect/edit banked currencies and control public rankings from a browser. Shared categories apply changes to participating servers; unshared categories stay local.

![Web administration panel](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/network31/web-admin.png)

## Enable and connect

1. Start the server once to generate **`config/cobblegacha/server-admin.properties`**.
2. Stop it, set `web.enabled=true`, and choose `web.port` (default **8765**). Each server on the same machine needs a different web port.
3. Set **`COBBLEGACHA_WEB_TOKEN`** in the server's launch environment to a long, random secret. Restart the server.
4. On the server machine, open **`http://127.0.0.1:8765`** (or your configured port), enter the token and click **Connect**. It is the token you configured, not a Minecraft login password.

```properties
web.enabled=true
web.port=8765
```

The panel listens locally. For a remote host, use an SSH tunnel such as `ssh -N -L 8765:127.0.0.1:8765 user@minecraft-host`, then open the same localhost URL on your computer. Keep the token private; anyone with panel access and the token can use its admin controls. Rotate it in the launch environment and restart to revoke access. Sign out when finished.

## Controls

- Start or stop a selected limited banner.
- Search known players by name/UUID; inspect their stored currencies.
- Edit a selected balance with an audit reason and reviewed confirmation. If another operation changed it, refresh and review again.
- Enable/disable public rankings and see whether that setting applies locally or to the shared network.
- Open **Sync status** to check SQL, enabled categories and their last successful checks.

![Opening, scrolling and refreshing web sync status](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/network31/web-sync-guide.gif)

SQL and category selection are configured separately in **`network-sync.json`**. See [Network Sync and PostgreSQL](Network-Sync-and-SQL) for the complete setup and copyable examples. Enabling the browser panel alone does not enable SQL or cross-server sharing.
