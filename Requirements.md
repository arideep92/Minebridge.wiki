# Requirements

Before installing MineBridge, ensure your server environment meets the requirements outlined below.

---

## 1. Minecraft Server Requirements

- **Server Software**: A Bukkit-compatible Minecraft server. Paper or Purpur is recommended; Spigot is supported as an API-compatible target.
- **API Version**: Spigot API `1.20.6-R0.1-SNAPSHOT` (`api-version: '1.20'`).
- **Edition**: Minecraft: Java Edition.

---

## 2. Java Runtime

- **Java Version**: **Java 21 or newer** is required.
- Ensure that Java 21 is installed and set as the default runtime for your server.

Check your Java version by running:

```bash
java -version
```

---

## 3. Discord Requirements

MineBridge 1.3.0 supports two integration modes. Your Discord requirements depend on the mode you configure:

### For BOT Mode (Bidirectional Chat & Events)

To use `BOT` mode, you need:

1. **A Discord Account & Server**: Administrator access or permission to add bots.
2. **A Discord Bot Application**: Created via the [Discord Developer Portal](https://discord.com/developers/applications).
3. **A Valid Bot Token**: Configured via `discord.bot-token` or the `MINEBRIDGE_BOT_TOKEN` environment variable.
4. **Privileged Gateway Intent**: **Message Content Intent** must be enabled under your application's **Bot** tab in the Discord Developer Portal.
5. **A Discord Text Channel**: A 17–20 digit Snowflake channel ID (`discord.channel-id`).
6. **Bot Permissions**: The bot must have the following permissions in the target channels:
   - View Channels
   - Send Messages
   - Embed Links
   - Read Message History

### For WEBHOOK Mode (Outbound Relay Only)

To use `WEBHOOK` mode, you need:

1. **A Discord Account & Server**: Permission to manage webhooks in your target channel.
2. **A Discord Webhook URL**: Created via channel **Settings** → **Integrations** → **Webhooks** → **New Webhook**.
3. **Valid Webhook URL Format**: Must be an HTTPS URL starting with `https://discord.com/api/webhooks/` or `https://discordapp.com/api/webhooks/`.
4. **No Bot Application Required**: Webhook mode does not require a Discord bot account, bot token, or gateway connection.

> [!IMPORTANT]
> WEBHOOK mode is strictly outbound (Minecraft → Discord). If your server requires Discord chat to be relayed into Minecraft, you must use **BOT Mode**.

---

## 4. Permissions Plugin (Optional)

- **LuckPerms**: LuckPerms 5.x is supported as an optional soft dependency.
- **Not a Hard Dependency**: MineBridge runs normally without LuckPerms installed.
- **Prefix Support**: When LuckPerms is installed, player prefixes can be displayed in chat and event templates using the `{prefix}` placeholder.
- **Fallback**: If LuckPerms is absent, `{prefix}` resolves safely to an empty string (`""`).

---

## 5. Network Requirements

- **Outbound Internet Access**:
  - **Discord**: The Minecraft server must be able to make outbound HTTPS connections (port 443) to `discord.com` and `discordapp.com` for chat relay, webhooks, and gateway connections.
  - **Modrinth (Update Checker)**: If the update checker is enabled (`update-checker.enabled: true`), the server needs outbound HTTPS access to `api.modrinth.com` to check for newer releases.
- **Core Functionality Independence**: The plugin's core functionality (chat synchronization, webhook relay, death messages, achievements, and event embeds) does not depend on the update checker. If `api.modrinth.com` is unreachable or blocked by firewall rules, an error is logged to console and MineBridge continues to operate normally.
- **Firewall Rules**: Ensure firewalls or hosting network restrictions do not block outbound HTTPS traffic to required services.

---

## 6. Security Guidance

- **Bot Tokens**: Never publish, share, or commit Discord bot tokens to public repositories. Prefer using the `MINEBRIDGE_BOT_TOKEN` environment variable in production.
- **Webhook URLs**: Discord webhook URLs contain embedded credentials (`https://discord.com/api/webhooks/<id>/<token>`). Treat webhook URLs with the same secrecy as bot tokens; anyone with the URL can post messages to your channel.
- **Automatic Masking**: MineBridge automatically scrubs bot tokens and webhook URLs from server logs, console warnings, and `/minebridge status` outputs.

---

## 7. Recommended Setup

For the best experience, we recommend:

- Paper 1.20.6 running on Java 21
- A dedicated Discord channel for Minecraft chat
- For BOT mode: `MINEBRIDGE_BOT_TOKEN` configured as an environment variable
- Stable outbound internet connectivity

---

## Useful Links

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Features](Features)
- [Compatibility](Compatibility)
- [Commands & Permissions](Commands-and-Permissions)
- [GitHub Repository](https://github.com/aridrochatterjee/Minebridge)
- [Modrinth](https://modrinth.com/plugin/minebridge)
