# Features

MineBridge v1.4.0 delivers a modern, high-performance bridge between Minecraft and Discord with three supported integration modes, modular configuration, DiscordSRV-inspired minimalistic embeds, bidirectional Markdown translation, and strict privacy filtering.

---

## Table of Contents

1. [Three Integration Modes](#1-three-integration-modes)
   - [BOT Mode](#bot-mode)
   - [WEBHOOK Mode](#webhook-mode)
   - [HYBRID Mode](#hybrid-mode)
   - [Transport Architecture Matrix](#transport-architecture-matrix)
2. [DiscordSRV-Inspired Notification Redesign](#2-discordsrv-inspired-notification-redesign)
   - [Compact Author-Style Event Embeds](#compact-author-style-event-embeds)
   - [Complete Elimination of Redundant Timestamps & Footers](#complete-elimination-of-redundant-timestamps--footers)
   - [Event Types & Accent Color Palette](#event-types--accent-color-palette)
   - [Server Lifecycle Notifications (ONLINE / OFFLINE)](#server-lifecycle-notifications-online--offline)
3. [Chat Synchronization & Formatting Engine](#3-chat-synchronization--formatting-engine)
   - [Minecraft → Discord Markdown Translation](#minecraft--discord-markdown-translation)
   - [Discord → Minecraft Formatting & Security](#discord--minecraft-formatting--security)
   - [Discord Attachments in Minecraft](#discord-attachments-in-minecraft)
   - [Skin Avatar Resolution Service (SkinAvatarService)](#skin-avatar-resolution-service-skinavatarservice)
   - [Long Message Splitting (WebhookMessageSplitter)](#long-message-splitting-webhookmessagesplitter)
   - [Webhook Identity & Payload Sanitization](#webhook-identity--payload-sanitization)
4. [Strict Global Chat & Privacy Filtering](#4-strict-global-chat--privacy-filtering)
   - [ChatClassifier Security Engine](#chatclassifier-security-engine)
   - [Cross-World Chat Scoping](#cross-world-chat-scoping)
   - [Sliding-Window Deduplication (ChatDeduplicator)](#sliding-window-deduplication-chatdeduplicator)
5. [Five Optional Plugin Integrations](#5-five-optional-plugin-integrations)
   - [LuckPerms](#luckperms)
   - [Vault](#vault)
   - [EssentialsX](#essentialsx)
   - [Multiverse-Core](#multiverse-core)
   - [PlaceholderAPI (PAPI)](#placeholderapi-papi)
6. [Decoupled Startup Lifecycle & Recovery](#6-decoupled-startup-lifecycle--recovery)
7. [Modrinth Update Checker](#7-modrinth-update-checker)

---

## 1. Three Integration Modes

MineBridge supports three distinct integration modes configured via `discord.mode` in `config.yml`:

### BOT Mode
- **Overview**: Connects directly to Discord's Gateway API via JDA 5.6.1.
- **Direction**: Full **bidirectional** synchronization (Minecraft ↔ Discord).
- **Inbound Relay**: Listens in real-time to the configured channel and relays Discord chat to Minecraft players.
- **Outbound Relay**: Sends player messages and embeds using the Discord bot user identity.
- **Requirements**: Discord Bot Application, Bot Token, Text Channel ID, and Privileged Gateway Intents (Message Content and Server Members).

### WEBHOOK Mode
- **Overview**: Delivers messages and rich embeds using Discord's asynchronous HTTP webhooks via OkHttp.
- **Direction**: **Outbound-only** (Minecraft → Discord).
- **Lightweight**: Zero gateway connections, zero WebSocket threads, zero bot accounts required.
- **Dynamic Identity**: Renders messages with dynamic player usernames (`{prefix}{player}`) and player skin head avatars (`https://mc-heads.net/avatar/{uuid}/100`).
- **Requirements**: Discord Webhook URL.

### HYBRID Mode
- **Overview**: Pairs high-fidelity webhook outbound delivery with real-time gateway bot inbound reception.
- **Direction**: Full **bidirectional** chat synchronization.
- **Minecraft → Discord**: Outbound player chat is sent exclusively via Webhooks, displaying dynamic player skin head avatars and custom prefixes. The Bot NEVER echoes outbound Minecraft chat, ensuring zero duplicate messages.
- **Discord → Minecraft**: Inbound Discord messages are received via JDA's gateway listener. Webhook messages and bot messages are filtered out, preventing feedback loops.
- **Event Embeds**: Routed through **exactly one** configured path (`hybrid.event-delivery: WEBHOOK | BOT`, default: `WEBHOOK`), preventing duplicate notifications.
- **Failure Resilience**: Webhook delivery and bot gateway operate as independent decoupled components:
  - If the bot gateway temporarily disconnects or reconnects, outbound player chat and notifications continue uninterrupted.
  - If the webhook encounters HTTP rate-limiting, inbound Discord chat continues uninterrupted.

### Transport Architecture Matrix

| Direction / Feature | BOT Mode | WEBHOOK Mode | HYBRID Mode |
|---|---|---|---|
| **Minecraft → Discord Chat** | Bot gateway message | Webhook delivery | **Webhook delivery** (dynamic skin heads) |
| **Discord → Minecraft Chat** | Bot gateway listener | Unsupported (one-way) | **Bot gateway listener** |
| **Event Notifications** | Bot channel embeds | Webhook embeds | **Single configured path** (`WEBHOOK` or `BOT`) |
| **Discord Bot Connection** | Required | Not connected | **Required** (inbound chat, gateway events) |
| **Discord Webhook** | Not required | Required | **Required** (outbound chat, default events) |
| **Player Identity on Discord** | Single bot identity | Dynamic player avatar | **Dynamic player avatar** |
| **Discord Attachments in MC** | Yes (`[image.png]`) | Unsupported | **Yes** (`[image.png]`) |
| **Failure Isolation** | Gateway dependent | HTTP worker only | **Decoupled independent workers** |

---

## 2. DiscordSRV-Inspired Notification Redesign

### Compact Author-Style Event Embeds

MineBridge v1.4.0 completely redesigns all Discord event notifications (~60–70% vertical height reduction). Instead of heavy, oversized embed cards, MineBridge uses DiscordSRV-style minimal embeds:

- **Single-line author identity**: Combines player name, action, and avatar into the author header.
- **Player Skin Head Avatars**: Automatically fetches 64px head avatars via `SkinAvatarService` (`https://mc-heads.net/avatar/{player}/64`).
- **No redundant descriptions or fields**: Eliminates bloated fields like `Killer`, `Cause`, or `Victim` when the author or description already conveys the information.

### Complete Elimination of Redundant Timestamps & Footers

1. **Why Embed Timestamps Were Removed**:
   Discord natively displays its own message timestamp beside every message and embed posted in a channel. Adding an internal embed timestamp (`setTimestamp()`) creates redundant, duplicate timestamps that clutter channel history. In v1.4.0, default embed timestamps have been completely removed across all event embeds.
2. **Clean Default Footers**:
   Default branding footers (`MineBridge | Minecraft Events`) have been removed (`DEFAULT_FOOTER = ""`). An embed footer is displayed **only** if explicitly configured by the administrator under `embeds.footer.text` in `advanced.yml`.

### Event Types & Accent Color Palette

```
  JOIN           FIRST JOIN       LEAVE          DEATH         ADVANCEMENT     CHALLENGE
[Emerald]          [Gold]       [Soft Red]    [Crimson Red]     [Sky Blue]      [Challenge Gold]
 #43B581          #FAA61A        #EF5350        #E74C3C          #3498DB          #F1C40F
```

| Event Type | Author Header Format | Color | Description / Body |
|---|---|---|---|
| **JOIN** | `Player joined the server` | `#43B581` (Emerald) | No redundant description. |
| **FIRST JOIN** | `Player joined for the first time!` | `#FAA61A` (Gold) | Clean welcome description. |
| **LEAVE** | `Player left the server` | `#EF5350` (Soft Red) | No redundant description. |
| **DEATH** | `Player` (with head avatar) | `#E74C3C` (Crimson) | Clear death message in description (e.g. `Player fell from a high place`). Redundant killer/cause fields removed. |
| **ADVANCEMENT** | `Player has made the advancement [Title]` | `#3498DB` (Sky Blue) | Clean category accent, no giant card. |
| **CHALLENGE** | `Player has completed the challenge [Title]` | `#F1C40F` (Challenge Gold) | Highlighted challenge completion. |

#### Advancement Category Color Palette

When advancements are unlocked, MineBridge applies subtle category-specific colors:
- **Story**: `#3498DB` (Sky Blue)
- **Nether**: `#D35400` (Nether Rust / Crimson)
- **End**: `#9B59B6` (End Purple)
- **Adventure**: `#1ABC9C` (Adventure Turquoise)
- **Husbandry**: `#2ECC71` (Nature Green)
- **Other**: `#3498DB` (Sky Blue)

### Server Lifecycle Notifications (ONLINE / OFFLINE)

MineBridge includes server lifecycle notifications configured under `server-events` in `events.yml` (disabled by default for backward compatibility):

- **SERVER ONLINE**: Author header displaying the server name (and icon if configured), subtle green accent (`#43B581`), and description `Server is online`.
- **SERVER OFFLINE**: Author header with server name, subtle soft red accent (`#EF5350`), and description `Server is offline`.

---

## 3. Chat Synchronization & Formatting Engine

### Minecraft → Discord Markdown Translation

The `MinecraftToDiscordFormatter` converts Minecraft formatting codes (`&` and `§`, including Spigot hex colors `§x...`, `&#...`, and `{#...}`) into native Discord Markdown:

| Minecraft Code | Style | Discord Markdown |
|---|---|---|
| `&l` / `§l` | Bold | `**text**` |
| `&o` / `§o` | Italic | `*text*` |
| `&n` / `§n` | Underline | `__text__` |
| `&m` / `§m` | Strikethrough | `~~text~~` |
| `&k` / `§k` | Obfuscated | `||spoiler||` |
| `&r` / `§r` | Reset | Closes active formatting styles in reverse order |

**Security Guarantees**:
- User-supplied Markdown characters (e.g. `*`, `_`, `~`, `|`, `` ` ``) are escaped so player chat cannot break Discord embed styling.
- Mass mentions (`@everyone` and `@here`) are automatically defused.
- Hex color sequences are safely normalized away since Discord plain messages do not support custom hex font colors.

### Discord → Minecraft Formatting & Security

The `DiscordToMinecraftFormatter` translates Discord Markdown into Minecraft chat codes:

- `**bold**` → `§lbold§r`
- `*italic*` / `_italic_` → `§oitalic§r`
- `__underline__` → `§nunderline§r`
- `~~strikethrough~~` → `§mstrikethrough§r`
- `` `code` `` / ```` ```code``` ```` → `§7code§r`
- `||spoiler||` → `§7[Spoiler: spoiler]§r`
- `<https://example.com>` → `https://example.com` (angle brackets stripped)

**Security & Anti-Spoofing Protection**:
- Raw `§` section signs from Discord messages are **strictly stripped**. Discord users cannot inject Minecraft color codes, fake administrator tags, or manipulate chat formatting.

### Discord Attachments in Minecraft

When Discord users upload images or files, MineBridge formats readable attachment pills into the Minecraft chat stream (e.g. `[screenshot.png]`). This can be toggled via `formatting.discord-to-minecraft.show-attachments` in `advanced.yml`.

### Skin Avatar Resolution Service (`SkinAvatarService`)

For Webhook deliveries, MineBridge uses a dedicated, non-blocking avatar resolution engine:
- Supports `{uuid}` and `{player}` placeholders (default: `https://mc-heads.net/avatar/{uuid}/100`).
- **Bounded In-Memory TTL Cache**: Caches resolved URLs using `ConcurrentHashMap` (default TTL: 60 minutes, max 2000 entries).
- **Cache Invalidation**: Automatically clears cached entries on player quit and `/mb reload`.
- **Graceful Fallback**: Offline or unresolvable skins gracefully fall back to `"Steve"`.

### Long Message Splitting (`WebhookMessageSplitter`)

Discord enforces a 2000-character limit per webhook payload. When outbound player messages exceed 2000 characters, `WebhookMessageSplitter`:
- Automatically splits the text into valid segments (`<= 2000` chars).
- **Natural Boundary Detection**: Finds optimal split points at newline (`\n`) or space (` `) boundaries.
- **Surrogate Pair Protection**: Never splits between high and low UTF-16 surrogates, guaranteeing emoji characters remain intact.
- **Style Preservation**: Automatically closes open Markdown tags at the end of a segment and reopens them at the start of the next segment.

### Webhook Identity & Payload Sanitization

- Webhook usernames are constrained to 1–80 characters.
- Disallowed Discord system usernames (such as `"clyde"`) are automatically replaced.
- Avatar URLs are validated for `http://` or `https://` protocol and a 2048-character length limit.

---

## 4. Strict Global Chat & Privacy Filtering

### ChatClassifier Security Engine

MineBridge guarantees that private and restricted conversations are never forwarded to Discord:

1. **Whispers & Direct Messages**: Commands like `/msg`, `/tell`, `/whisper`, `/w`, `/r`, `/pm`, `/dm`, `-> player`, `[PM] to ...` are filtered.
2. **Channel Prefixes**: Bracketed or tagged messages starting with `[Party]`, `[Staff]`, `[StaffChat]`, `[AdminChat]`, `[Local]`, `[Faction]`, `[Guild]`, `@p`, `@s`, `@a`, `@f`, `@g` are rejected.
3. **Command Executions**: Messages beginning with `/` are filtered out.
4. **Citizens NPCs**: Entities with `NPC` metadata are excluded.
5. **Audience Inspection**: MineBridge checks recipient lists against the online player collection. If an event targets only a subset of online players, it is treated as private/local chat and rejected.
6. **Cancelled Events**: Events cancelled by other plugins are discarded at `EventPriority.MONITOR`.

### Cross-World Chat Scoping

Configured under `chat-routing.cross-world` in `advanced.yml`:

- **`GLOBAL`** (default): Relays messages only if delivered to all online players server-wide.
- **`PER_WORLD`**: Relays messages if delivered to all online players in the sender's current world.
- **`FILTERED`**: Relays messages only if the sender is currently in one of the worlds listed in `enabled-worlds`.

### Sliding-Window Deduplication (`ChatDeduplicator`)

MineBridge uses a thread-safe sliding 2.0-second time-window cache keyed by `(PlayerUUID, MessageContent)`. Even when Paper's modern Adventure pipeline and legacy Bukkit listeners fire simultaneously, duplicate relays are prevented.

---

## 5. Five Optional Plugin Integrations

All five integrations are **100% optional soft dependencies**:

```
                       MineBridge ChatMetadataService
                                     │
     ┌──────────────┬────────────────┼──────────────┬──────────────┐
     ▼              ▼                ▼              ▼              ▼
 LuckPerms        Vault         EssentialsX     Multiverse      PlaceholderAPI
Prefix/Suffix   Fallback Chat    Nicknames     World Aliases     Admin Templates
```

### LuckPerms
- Resolves context-aware `{prefix}` and `{suffix}` directly via LuckPerms native API.
- Color codes (`§`, `&`) are stripped from prefixes for clean Discord display.
- Takes precedence over Vault when both are present.

### Vault
- Fallback chat prefix provider when LuckPerms is absent.
- Resolves `net.milkbowl.vault.chat.Chat` and `Permission` via Bukkit `ServicesManager`.

### EssentialsX
- Resolves player nicknames via `{nickname}` and `{display_name}`, stripping nickname tildes (`~`) and color codes.
- **Identity Integrity**: `{player}` **always** returns the genuine account username (`player.getName()`), preventing nickname spoofing in Discord moderation logs.
- EssentialsX whispers (`/msg`) and muted players are never relayed.

### Multiverse-Core
- Resolves custom world aliases (`{world_alias}`) with automatic fallback to Bukkit world names (`{world}`).

### PlaceholderAPI (PAPI)
- Allows arbitrary `%...%` placeholders in administrator configuration templates.
- **Security Invariant**: Evaluated **strictly** on configuration templates prior to message interpolation. Player chat content (`{message}`) is **never** evaluated by PlaceholderAPI, preventing arbitrary variable execution.

---

## 6. Decoupled Startup Lifecycle & Recovery

- If `discord.bot-token` or `discord.webhook.url` is missing on first boot, MineBridge logs an actionable warning and enters `INVALID_CONFIGURATION`.
- The plugin **remains fully enabled**. All in-game listeners and commands remain active.
- After entering credentials in `config.yml`, running `/minebridge reload` validates the candidate in memory, initializes the services, and transitions directly to `CONNECTED` (BOT) or `READY` (WEBHOOK/HYBRID) **without restarting the server**.

---

## 7. Modrinth Update Checker

- Connects to Modrinth API v2 (`https://api.modrinth.com/v2/project/minebridge/version`) once during startup on an asynchronous background thread.
- Compares semantic versioning for newer stable releases.
- Delivers in-game notifications to online administrators (`minebridge.admin`) on startup and upon player login (`notifications.admin-update-notification-on-join`).
- Fully toggleable via `update-checker.enabled` in `config.yml`.

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/aridrochatterjee/MineBridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
