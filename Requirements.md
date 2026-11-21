# Requirements

Before installing MineBridge, make sure your server environment meets the hardware, software, and network requirements detailed below.

---

## 1. Minecraft Server Environment

- **Minecraft Edition**: Minecraft: Java Edition.
- **Server Software**:
  - **Paper 1.20+** (Recommended): Fully tested and verified on Paper 1.20.6. Includes native support for Paper's modern Adventure-based `AsyncChatEvent`.
  - **Purpur 1.20+**: Fully tested and compatible.
  - **Spigot 1.20+**: Supported as an API-compatible target (`Spigot API 1.20.6-R0.1-SNAPSHOT` / `api-version: '1.20'`). Uses `AsyncPlayerChatEvent`.
- **Java Runtime**: **Java 21 or newer** is strictly required. Verify your Java version:
  ```bash
  java -version
  ```

---

## 2. Discord Requirements

Discord requirements depend on which integration mode you select:

### BOT Mode (Bidirectional Sync & Rich Embeds)
- **Discord Bot Application**: Created via the [Discord Developer Portal](https://discord.com/developers/applications).
- **Bot Token**: Provided via `discord.bot-token` or the `MINEBRIDGE_BOT_TOKEN` environment variable.
- **Privileged Gateway Intent**: **Message Content Intent** must be toggled **ON** in the Discord Developer Portal under the **Bot** tab. Without this, the bot cannot read messages in Discord to forward them to Minecraft.
- **Discord Text Channel**: A 17–20 digit Snowflake channel ID (`discord.channel-id`).
- **Channel Permissions**: The bot must have:
  - View Channels
  - Send Messages
  - Embed Links
  - Read Message History

### WEBHOOK Mode (Outbound Relay Only)
- **Discord Webhook URL**: Created in Discord under **Channel Settings** → **Integrations** → **Webhooks**.
- **URL Format**: Must be a valid HTTPS Discord webhook URL starting with `https://discord.com/api/webhooks/` or `https://discordapp.com/api/webhooks/`.
- **No Bot Application Required**: Webhook mode requires no Discord bot application, bot token, or privileged gateway intents.
- **Outbound-Only**: Webhooks cannot receive incoming Discord chat.

---

## 3. Optional Compatibility Integrations (Soft Dependencies)

MineBridge is a **100% standalone plugin**. None of the following plugins are mandatory. When installed, MineBridge activates fail-safe reflection adapters:

| Plugin | Supported Version | Purpose in MineBridge |
|---|---|---|
| **LuckPerms** | 5.x | Context-aware player prefixes (`{prefix}`) and suffixes (`{suffix}`) with non-blocking cached lookups. |
| **Vault** | 1.7+ | Fallback Chat and Permission provider resolution when LuckPerms is absent. |
| **EssentialsX** | 2.x | Player nickname resolution via `{nickname}` and `{display_name}` with color code/tilde cleaning. |
| **Multiverse-Core** | 4.x | World alias resolution (`{world_alias}`) and cross-world chat scoping. |
| **PlaceholderAPI** | 2.x | Expansion of arbitrary `%...%` placeholders in administrator-configured templates. |

> [!NOTE]
> All optional hooks use isolated error handling (`HookUtil`). If any third-party plugin encounters an error or is uninstalled, MineBridge continues operating normally without crashing.

---

## 4. Network Requirements

- **Outbound HTTPS (Port 443)**:
  - **Discord**: Outbound HTTPS connectivity to `discord.com` and `discordapp.com` is required for gateway connections, message sending, and webhooks.
  - **Modrinth (Update Checker)**: Outbound HTTPS connectivity to `api.modrinth.com` is required if `update-checker.enabled: true`.
- **Core Functionality Independence**: Core Minecraft operations, local commands, and event formatting never depend on external network connectivity. If Discord or Modrinth endpoints are unreachable, an error is logged and the server remains completely stable.
- **Firewall Configuration**: Ensure hosting firewalls allow outbound HTTPS connections over TCP port 443.

---

## 5. Security Best Practices

- **Bot Tokens**: Never share or commit your bot token to public version control. In production environments, use the `MINEBRIDGE_BOT_TOKEN` environment variable.
- **Webhook URLs**: Discord webhook URLs contain embedded authentication tokens. Treat them with the same secrecy as bot tokens.
- **Secret Scrubbing**: MineBridge automatically scrubs bot tokens and webhook URLs in console logs, error diagnostics, and `/minebridge status` outputs.

---

## Related Guides

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Compatibility](Compatibility)
- [Commands & Permissions](Commands-and-Permissions)
