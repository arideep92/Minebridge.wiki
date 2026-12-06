# Frequently Asked Questions

---

## Table of Contents

1. [General](#general)
2. [Integration Modes (BOT vs WEBHOOK vs HYBRID)](#integration-modes-bot-vs-webhook-vs-hybrid)
3. [Installation & Lifecycle](#installation--lifecycle)
4. [Modular Configuration Architecture](#modular-configuration-architecture)
5. [Discord Notification Redesign & Bot Presence](#discord-notification-redesign--bot-presence)
6. [Chat, Markdown & Privacy](#chat-markdown--privacy)
7. [Integrations & Placeholders](#integrations--placeholders)
8. [Commands & Administration](#commands--administration)
9. [Security](#security)

---

## General

### What is MineBridge?
MineBridge is a high-performance, lightweight Minecraft–Discord integration plugin for Paper, Purpur, and Spigot 1.20.6 servers. It synchronizes in-game chat, player connections, deaths, advancements, and server lifecycle events with Discord channels.

### Which Minecraft versions and platforms are supported?
MineBridge targets **Java 21** and the **Spigot API 1.20.6**. It is compiled and fully verified against **Paper 1.20.6** and **Purpur 1.20.6**, natively utilizing modern Paper Adventure features where available.

---

## Integration Modes (BOT vs WEBHOOK vs HYBRID)

### What is the difference between BOT, WEBHOOK, and HYBRID modes?

| Feature | BOT Mode | WEBHOOK Mode | HYBRID Mode |
|---|---|---|---|
| **Minecraft → Discord Chat** | Bot gateway message | Webhook delivery | **Webhook delivery** (dynamic skin heads) |
| **Discord → Minecraft Chat** | Bot gateway listener | Unsupported (one-way) | **Bot gateway listener** |
| **Event Embeds** | Bot channel embeds | Webhook embeds | **Single configured path** (`WEBHOOK` default, or `BOT`) |
| **Discord Bot Required** | Yes (Token + Intents) | No | **Yes** (Token + Intents) |
| **Discord Webhook Required** | No | Yes (Webhook URL) | **Yes** (Webhook URL) |
| **Player Identity on Discord** | Single bot identity | Dynamic player avatar | **Dynamic player avatar** |

### Why should I choose HYBRID mode?
HYBRID mode gives you the best of both worlds:
1. **Dynamic Player Avatars**: When players chat in Minecraft, their messages appear on Discord via Webhooks with their actual skin head avatar (`https://mc-heads.net/avatar/{player}/100` — works for both online and cracked/offline accounts) and LuckPerms prefix.
2. **Two-Way Chat**: The Discord bot listens to the channel and relays real-time Discord messages back into Minecraft.
3. **Decoupled Failure Isolation**: If the bot disconnects, player chat continues sending via Webhooks. If webhooks encounter rate limits, inbound chat continues uninterrupted.

### Can I run MineBridge without creating a Discord bot application?
Yes! Use **WEBHOOK Mode** (`discord.mode: WEBHOOK`). You only need to create a Discord webhook in your channel settings and paste the URL into `config.yml`. No bot accounts, tokens, or Developer Portal setup required.

---

## Installation & Lifecycle

### Why did MineBridge show an `INVALID_CONFIGURATION` warning on first boot?
In MineBridge v1.4.3, missing credentials do **not** disable the plugin or crash the server. MineBridge enters the non-fatal `INVALID_CONFIGURATION` state while keeping in-game commands and listeners fully active. Once you enter your credentials in `plugins/MineBridge/config.yml`, simply run `/mb reload` to transition directly to active operation without restarting the server.

### Do I need to restart my Minecraft server when modifying configuration files?
No. Running `/minebridge reload` (or `/mb reload`) dynamically validates configuration changes across all four modular files and updates active services in-place. If any errors are detected, the reload aborts safely without affecting running services.

### Can I switch between BOT, WEBHOOK, and HYBRID modes without restarting?
Yes. Changing `discord.mode` in `config.yml` and running `/mb reload` triggers runtime mode switching across all 9 mode combinations, shutting down previous workers and starting target services cleanly.

---

## Modular Configuration Architecture

### Why is configuration split into four modular files?
The modular configuration provides clean organization:
- **`config.yml`**: Core settings, mode, credentials, and feature toggles.
- **`messages.yml`**: User-facing chat and event message templates.
- **`events.yml`**: Notification routing, channel overrides, embed toggles/styling, and categories.
- **`advanced.yml`**: Cross-world routing, Markdown translation toggles, webhook identity/avatar, bot presence/activity, integration toggles, and footers.

### How does automatic legacy migration work?
When upgrading an existing server from single-file setups, MineBridge automatically detects legacy keys on startup, generates an idempotent safety backup in `plugins/MineBridge/backups/config-legacy-YYYYMMDD-HHmmss.yml`, and maps all 108 settings into the four modular files with zero data loss.

---

## Discord Notification Redesign & Bot Presence

### How do player join/leave embeds differ from death/advancement embeds?
Player join, first-join, and leave notifications (`PLAYER JOINED`, `WELCOME TO THE SERVER`, `PLAYER LEFT`) use classic card embeds with `Player`/`Status` fields, timestamps, and `MineBridge | Minecraft Events` footer branding (and can be switched to plain text via `player-events.embeds.enabled: false` in `events.yml`). Death, advancement, challenge, and server online/offline embeds stay compact without default timestamps or footers unless customized.

### Can I customize the Discord bot status and activity?
Yes! In **BOT** and **HYBRID** modes, configure `bot-presence` in `advanced.yml` (`status`, `activity`, `text`, `stream-url`) using `%online%`, `%max%`, and `%server%`.

### Can I customize embed footers?
Yes! You can specify custom footer text and an icon URL under `embeds.footer` in `advanced.yml`.

---

## Chat, Markdown & Privacy

### How does bidirectional Markdown translation work?
- **Minecraft → Discord**: Translates `&`/`§` codes (including hex colors) into Discord Markdown (`**bold**`, `*italic*`, `__underline__`, `~~strike~~`, `||spoiler||`). Escapes user Markdown and defuses `@everyone` / `@here`.
- **Discord → Minecraft**: Translates Discord Markdown into Minecraft `§` codes (`§l`, `§o`, `§n`, `§m`, `§7`). Strips raw `§` characters to prevent color injection or fake admin tags.

### Why aren't private messages (`/msg`, `/tell`) or party chat appearing in Discord?
MineBridge includes a strict `ChatClassifier` engine designed to protect player privacy. It automatically excludes whisper commands (`/msg`, `/tell`), channel tags (`[Party]`, `[Staff]`, `[Local]`), and messages sent to restricted audiences.

### Can I restrict chat relay to specific worlds?
Yes. Using `chat-routing.cross-world.mode` in `advanced.yml`, you can select `GLOBAL` (server-wide), `PER_WORLD` (world-wide), or `FILTERED` (restricted to worlds in `enabled-worlds`).

---

## Integrations & Placeholders

### Which third-party plugins are supported?
MineBridge v1.4.3 includes native optional hooks for five plugins:
1. **LuckPerms**: Group prefixes (`{prefix}`) and suffixes (`{suffix}`).
2. **Vault**: Fallback chat prefix and group metadata when LuckPerms is absent.
3. **EssentialsX**: Player nicknames (`{nickname}`, `{display_name}`) while preserving actual usernames (`{player}`).
4. **Multiverse-Core**: Custom world aliases (`{world_alias}`).
5. **PlaceholderAPI**: Administrator template expansions (`%...%`).

### Does PlaceholderAPI parse player chat messages?
No. By security design, PlaceholderAPI is **strictly restricted to administrator configuration templates** before message formatting occurs. Player chat text (`{message}`) is never evaluated by PlaceholderAPI, preventing arbitrary placeholder execution or injection exploits.

---

## Commands & Administration

### What commands are available?
All commands are accessible via `/minebridge` or `/mb`:
- `/mb help` — Command overview.
- `/mb status` — Mode-aware integration health, gateway/webhook diagnostics, and uptime.
- `/mb server` — Online player count and server capacity.
- `/mb players` — Online player list.
- `/mb reload` — Validates and reloads all four configuration files live.

### What permissions are needed?
The administrative permission is `minebridge.admin` (defaults to OP). It grants access to `/mb reload` and receives startup and on-join update alerts.

### Is `/mb status` safe to run publicly?
Yes. The output of `/mb status` completely scrubs sensitive credentials and never exposes bot tokens or webhook URLs.

---

## Security

### How can I keep my bot token and webhook URL safe?
Use environment variable expansion:
```yaml
discord:
  bot-token: "${MINEBRIDGE_BOT_TOKEN}"
  channel-id: "${MINEBRIDGE_CHANNEL_ID}"
  webhook:
    url: "${DISCORD_WEBHOOK_URL}"
```
Resolved values are kept in memory only and are never written to disk or logged.

---

## Related Documentation

- [Installation Guide](Installation)
- [Configuration Reference](Configuration)
- [Features](Features)
- [Troubleshooting](Troubleshooting)

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
