# Requirements & Prerequisites

This page outlines the system, software, network, and permission requirements for running MineBridge v1.4.0.

---

## Table of Contents

1. [Minecraft Server Requirements](#minecraft-server-requirements)
2. [Java Runtime Requirements](#java-runtime-requirements)
3. [Discord Requirements by Integration Mode](#discord-requirements-by-integration-mode)
   - [BOT Mode](#bot-mode)
   - [WEBHOOK Mode](#webhook-mode)
   - [HYBRID Mode](#hybrid-mode)
4. [Network & Firewall Endpoints](#network--firewall-endpoints)
5. [Optional Plugin Integrations](#optional-plugin-integrations)
6. [Next Steps](#next-steps)

---

## Minecraft Server Requirements

MineBridge is compiled against the **Spigot API 1.20.6** and is fully verified on modern Paper and Purpur servers.

| Server Platform | Version | Compatibility Status | Notes |
|---|---|---|---|
| **Paper** | `1.20.6` | **Tested & Recommended** | Takes full advantage of native `io.papermc.paper.event.player.AsyncChatEvent` and Adventure plain text component resolution. |
| **Purpur** | `1.20.6` | **Tested & Supported** | Binary-compatible fork of Paper; fully supported. |
| **Spigot** | `1.20.6` | **Supported (API Target)** | Operates using standard `org.bukkit.event.player.AsyncPlayerChatEvent`. |
| **CraftBukkit** | Legacy | Untested | Modern Spigot API methods are required. |

> [!IMPORTANT]
> MineBridge is a standalone server plugin for Bukkit/Spigot/Paper servers. It does not require Fabric, Forge, or client-side mods.

---

## Java Runtime Requirements

| Property | Requirement |
|---|---|
| **Java Version** | **Java 21 (LTS)** or newer |
| **Tested JVMs** | Eclipse Temurin 21, OpenJDK 21, Oracle JDK 21 |
| **Architecture** | x86_64 / arm64 |

To check your Java version, execute:

```bash
java -version
```

If your server starts with an older Java version (e.g. Java 17 or Java 11), the server will fail to load MineBridge with an `UnsupportedClassVersionError` (class file version 65.0).

---

## Discord Requirements by Integration Mode

The prerequisites depend on which integration mode you select in `config.yml`:

### BOT Mode

Requires a registered Discord Application with a Bot user:

1. **Discord Bot Token**:
   - Generated in the [Discord Developer Portal](https://discord.com/developers/applications).
   - Can be placed directly in `config.yml` or set via `${MINEBRIDGE_BOT_TOKEN}`.
2. **Channel ID**:
   - 17–20 digit Snowflake ID of your primary Discord chat channel.
3. **Privileged Gateway Intents**:
   - **Message Content Intent**: Mandatory for the bot to read user chat in Discord and relay it into Minecraft.
   - **Server Members Intent**: Recommended for member nickname and role resolution.
4. **Bot Channel Permissions**:
   - `View Channel`
   - `Send Messages`
   - `Embed Links`
   - `Read Message History`

### WEBHOOK Mode

Lightweight outbound-only delivery without bot accounts:

1. **Discord Webhook URL**:
   - Generated in Discord via *Channel Settings* → *Integrations* → *Webhooks*.
   - Format: `https://discord.com/api/webhooks/<id>/<token>` (or `discordapp.com`).
2. **Bot Account**: Not required.
3. **Gateway Intents**: Not required.
4. **Channel Permissions**: Not required (managed by webhook creator).

### HYBRID Mode

Combines Webhook outbound chat with Bot inbound reception:

1. **Discord Bot Token & Channel ID**:
   - Required for inbound Discord → Minecraft chat relay and gateway events.
2. **Discord Webhook URL**:
   - Required for outbound Minecraft → Discord player chat with dynamic skin head avatars.
3. **Gateway Intents**:
   - **Message Content Intent** is mandatory for inbound chat relay.
4. **Bot Channel Permissions**:
   - `View Channel`, `Read Message History` (and `Send Messages`, `Embed Links` if `hybrid.event-delivery` is set to `BOT`).

---

## Network & Firewall Endpoints

MineBridge requires outbound network access over port **443 (HTTPS / WSS)** to the following external domains:

| Endpoint Domain | Protocol | Purpose | Required By |
|---|---|---|---|
| `discord.com` | HTTPS / REST | Webhook dispatch, Discord REST API | BOT, WEBHOOK, HYBRID |
| `discordapp.com` | HTTPS / REST | Legacy Discord webhook endpoint alias | WEBHOOK, HYBRID |
| `gateway.discord.gg` | WebSocket (WSS) | Real-time Discord gateway connection | BOT, HYBRID |
| `mc-heads.net` | HTTPS / REST | Player skin head avatar resolution | WEBHOOK, HYBRID |
| `api.modrinth.com` | HTTPS / REST | Startup release version check | Update Checker |

> [!NOTE]
> If outbound access to `api.modrinth.com` is blocked by a strict firewall, the update checker logs a non-fatal warning to console, but core plugin operations continue unaffected.

---

## Optional Plugin Integrations

MineBridge includes native soft-dependency adapters for five popular plugins. **None of these are required.**

| Integration | Supported Version | Purpose |
|---|---|---|
| **LuckPerms** | 5.x+ | Effective player prefixes (`{prefix}`) and suffixes (`{suffix}`) with context awareness. |
| **Vault** | 1.7+ | Fallback Chat and Permission provider resolution when LuckPerms is absent. |
| **EssentialsX** | 2.20+ | Player nicknames (`{nickname}`) and display names (`{display_name}`). |
| **Multiverse-Core** | 4.x+ | World aliases (`{world_alias}`) and cross-world scoping. |
| **PlaceholderAPI** | 2.11+ | Safe evaluation of arbitrary `%...%` placeholders in configured templates. |

If any or all of these plugins are absent, MineBridge functions completely standalone with zero warnings and zero runtime overhead.

---

## Next Steps

- Follow the [Installation Guide](Installation) to install and configure MineBridge.
- View [Configuration](Configuration) for details on modular YAML settings.

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/aridrochatterjee/MineBridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
