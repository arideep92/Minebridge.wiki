# Frequently Asked Questions

---

## Table of Contents

1. [General](#general)
2. [Installation & Lifecycle](#installation--lifecycle)
3. [Chat, Privacy & Scoping](#chat-privacy--scoping)
4. [Integrations & Placeholders](#integrations--placeholders)
5. [Commands & Administration](#commands--administration)
6. [Security](#security)

---

## General

### What is MineBridge?
MineBridge is a lightweight, high-performance Minecraft-to-Discord bridge plugin for Paper, Purpur, and Spigot 1.20.6 servers. It connects in-game chat and events (joins, leaves, deaths, advancements) with Discord channels.

### What integration modes does MineBridge support?
MineBridge 1.3.1 supports exactly two distinct integration modes:
- **`BOT` Mode**: Bidirectional Minecraft ↔ Discord synchronization powered by JDA (Java Discord API). Allows Discord users to chat into Minecraft and in-game players to chat into Discord.
- **`WEBHOOK` Mode**: Lightweight outbound-only (Minecraft → Discord) delivery using Discord webhooks. Does not require creating a Discord bot application or running gateway threads.

### Which Minecraft versions and platforms are supported?
MineBridge targets Java 21 and the Spigot API 1.20.6. It is compiled and fully verified against Paper 1.20.6 and Purpur 1.20.6, taking advantage of modern Paper Adventure features where available.

---

## Installation & Lifecycle

### Why did MineBridge show an `INVALID_CONFIGURATION` warning on first startup?
In MineBridge 1.3.1, missing or unconfigured credentials (such as an empty bot token or webhook URL) do **not** disable the plugin or crash the server. MineBridge enters the non-fatal `INVALID_CONFIGURATION` state while keeping in-game commands and Minecraft event listeners active. Once you enter your credentials into `plugins/MineBridge/config.yml`, simply run `/mb reload` to transition directly into active operation without restarting the server.

### Do I need to restart my Minecraft server when modifying `config.yml`?
No. Running `/minebridge reload` (or `/mb reload`) dynamically validates configuration changes and updates integration services in-place. If any errors are detected in the configuration candidate, the reload safely aborts without affecting the running service.

### Can I switch between BOT and WEBHOOK modes without restarting?
Yes. Changing `discord.mode` in `config.yml` and executing `/mb reload` triggers runtime mode switching:
- **BOT → WEBHOOK**: Shuts down bot gateway threads, initializes the webhook worker, and reroutes listeners.
- **WEBHOOK → BOT**: Shuts down the webhook background worker, initializes JDA, and logs in the bot.

---

## Chat, Privacy & Scoping

### Why aren't private messages (`/msg`, `/tell`) or party chat appearing in Discord?
MineBridge includes a strict `ChatClassifier` designed to protect player privacy. It automatically excludes:
- Private whispers (`/msg`, `/tell`, `/whisper`, `/r`)
- Channel-prefixed messages (`[Party]`, `[Staff]`, `[Local]`, `[Faction]`, etc.)
- In-game commands
- Messages cancelled by other plugins

This ensures private conversations are never inadvertently leaked to Discord.

### Can I restrict chat synchronization to specific worlds?
Yes. Using `chat.cross-world.mode`, you can choose:
- **`GLOBAL`** (default): Relays messages only if delivered to all online players server-wide.
- **`PER_WORLD`**: Relays messages if delivered to all players in the sender's current world.
- **`FILTERED`**: Relays messages only if the sender is located in a world specified in `chat.cross-world.enabled-worlds`.

### How does MineBridge prevent duplicate messages on Paper servers?
MineBridge incorporates `ChatDeduplicator`, which maintains a thread-safe sliding 2.0-second time-window cache keyed by `(PlayerUUID, MessageContent)`. Even when dual chat pipelines (Paper Adventure `AsyncChatEvent` and standard Bukkit chat) or reload events trigger simultaneously, duplicate relays are suppressed.

---

## Integrations & Placeholders

### Which third-party plugins are supported?
MineBridge 1.3.1 includes native, optional hooks for five plugins:
1. **LuckPerms**: Player prefixes (`{prefix}`) and suffixes (`{suffix}`).
2. **Vault**: Fallback chat prefix and group metadata when LuckPerms is absent.
3. **EssentialsX**: Player nicknames (`{nickname}`, `{display_name}`) while preserving actual username (`{player}`) for moderation.
4. **Multiverse-Core**: World aliases (`{world_alias}`).
5. **PlaceholderAPI**: Administrator message template expansions (`%...%`).

### Are any of these integrations required?
No. All five integrations are **100% optional soft dependencies**. If none are installed, MineBridge operates normally using native Bukkit metadata.

### Does PlaceholderAPI parse player chat messages?
No. For security reasons, PlaceholderAPI expansion is **strictly restricted to administrator configuration templates** before message formatting occurs. Player chat text (`{message}`) is never evaluated by PlaceholderAPI, preventing arbitrary placeholder execution or injection exploits.

---

## Commands & Administration

### What commands are available?
All commands can be accessed via `/minebridge` or `/mb`:
- `/mb help` — Command overview.
- `/mb status` — Mode-aware integration health, queue diagnostics, and uptime.
- `/mb server` — Online player count and server capacity.
- `/mb players` — Online player list.
- `/mb reload` — Validates and reloads configuration in-place.

### What permissions are needed?
The primary administrative permission is `minebridge.admin` (defaults to OP). It grants access to `/mb reload` and receives startup update notifications from the Modrinth update checker.

### Is `/mb status` safe to run publicly?
Yes. The output of `/mb status` completely scrubs sensitive credentials and never exposes bot tokens or webhook URLs.

---

## Security

### How can I keep my Discord bot token safe?
- **Environment Variables**: MineBridge supports the `MINEBRIDGE_BOT_TOKEN` environment variable. When set, you can leave `discord.bot-token: ""` blank in `config.yml`.
- **Git Guidance**: Never commit `config.yml` with real bot tokens or webhook URLs to public version control repositories.
- **Revocation**: If a token or webhook URL is leaked, immediately regenerate or delete it from the Discord Developer Portal or Discord channel integration settings.

---

## Related Documentation

- [Introduction](Introduction)
- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Features](Features)
- [Compatibility](Compatibility)
- [Commands & Permissions](Commands-and-Permissions)
- [Troubleshooting](Troubleshooting)

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/aridrochatterjee/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
