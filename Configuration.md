# Configuration Guide

MineBridge v1.4.3 organizes all settings across **four modular YAML files** in `plugins/MineBridge/`, separating core connection settings, message templates, event notifications, and advanced technical options.

---

## Table of Contents

1. [Modular Architecture Overview](#1-modular-architecture-overview)
2. [Environment Variable Resolution](#2-environment-variable-resolution)
3. [Automated Legacy Migration & Safe Backups](#3-automated-legacy-migration--safe-backups)
4. [File 1: config.yml (Core Settings)](#4-file-1-configyml-core-settings)
5. [File 2: messages.yml (Message Templates)](#5-file-2-messagesyml-message-templates)
6. [File 3: events.yml (Event Routing & Embeds)](#6-file-3-eventsyml-event-routing--embeds)
7. [File 4: advanced.yml (Advanced Technical Settings)](#7-file-4-advancedyml-advanced-technical-settings)
8. [Complete Placeholder Reference Table](#8-complete-placeholder-reference-table)
9. [Practical Configuration Examples](#9-practical-configuration-examples)
   - [Example 1: Standard BOT Mode](#example-1-standard-bot-mode)
   - [Example 2: Lightweight WEBHOOK Mode](#example-2-lightweight-webhook-mode)
   - [Example 3: Production HYBRID Mode](#example-3-production-hybrid-mode)
10. [Reloading Configuration Live](#10-reloading-configuration-live)

---

## 1. Modular Architecture Overview

```text
plugins/MineBridge/
├── config.yml      # Core settings, connection credentials, mode, and master feature toggles
├── messages.yml    # User-facing chat, player, death, and advancement notification templates
├── events.yml      # Event notification routing, channel overrides, embed styling, and categories
└── advanced.yml    # Cross-world routing, Markdown translation, webhook identity/avatar, bot presence, footers, integrations
```

All four configuration files are automatically created when MineBridge first boots.

---

## 2. Environment Variable Resolution

MineBridge v1.4.3 supports inline environment variable resolution for sensitive credentials and channel IDs across configuration files:

- `${VAR_NAME}` — Expands the environment variable; flags a configuration error if unset.
- `${VAR_NAME:default_value}` — Expands the variable, falling back to `default_value` if unset.

Supported fields:
- `discord.bot-token` in `config.yml` (e.g. `bot-token: "${MINEBRIDGE_BOT_TOKEN}"`)
- `discord.channel-id` in `config.yml` (e.g. `channel-id: "${MINEBRIDGE_CHANNEL_ID}"`)
- `discord.webhook.url` in `config.yml` (e.g. `url: "${DISCORD_WEBHOOK_URL}"`)
- Channel ID overrides in `events.yml` (`player-events.channel-id`, `deaths.discord.channel-id`, `advancements.discord.channel-id`, `server-events.channel-id`)

> [!TIP]
> **Zero Leakage Security**: Resolved secrets are stored strictly in volatile memory. They are **never** written back to disk or exposed in `/mb status` or server console logs.

---

## 3. Automated Legacy Migration & Safe Backups

When upgrading an existing server from single-file `config.yml` configurations:
1. MineBridge automatically detects legacy single-file configurations on startup.
2. A timestamped safety backup is created under:
   ```text
   plugins/MineBridge/backups/config-legacy-YYYYMMDD-HHmmss.yml
   ```
3. All 108 existing configuration keys are automatically mapped into the four modular files with zero data loss.
4. Custom keys and comments are safely preserved in the backup file.
5. Migration is completely **idempotent**: once migrated, `migration.version: 1` in `advanced.yml` ensures subsequent restarts leave files untouched.

---

## 4. File 1: config.yml (Core Settings)

Controls integration mode selection, connection credentials, and high-level feature toggles.

```yaml
discord:
  mode: BOT
  bot-token: ""
  channel-id: ""
  webhook:
    url: ""

features:
  chat-relay: true
  join-leave: true
  deaths: true
  advancements: true
  server-status: true
  player-list: true

server:
  name: "Minecraft Server"

update-checker:
  enabled: true

notifications:
  admin-update-notification: true
  admin-update-notification-on-join: true

startup:
  banner: true
```

| Key | Default | Type | Description | Apply Via |
|---|---|---|---|---|
| `discord.mode` | `BOT` | String | Active integration mode: `BOT`, `WEBHOOK`, or `HYBRID`. | Reload |
| `discord.bot-token` | `""` | String | Discord bot token for BOT and HYBRID modes (supports `${VAR}`). | Reload |
| `discord.channel-id` | `""` | String | 17–20 digit Snowflake ID of primary Discord text channel. | Reload |
| `discord.webhook.url` | `""` | String | Discord Webhook URL for WEBHOOK and HYBRID modes (supports `${VAR}`). | Reload |
| `features.chat-relay` | `true` | Boolean | Master toggle for Minecraft ↔ Discord chat relay. | Reload |
| `features.join-leave` | `true` | Boolean | Master toggle for player join, leave, and first-join alerts. | Reload |
| `features.deaths` | `true` | Boolean | Master toggle for player death announcements. | Reload |
| `features.advancements` | `true` | Boolean | Master toggle for advancement and challenge announcements. | Reload |
| `features.server-status` | `true` | Boolean | Enables `/minebridge server` in-game status command. | Reload |
| `features.player-list` | `true` | Boolean | Enables `/minebridge players` in-game player list command. | Reload |
| `server.name` | `"Minecraft Server"` | String | Server name placeholder value used by `{server}` across templates. | Reload |
| `update-checker.enabled` | `true` | Boolean | Checks Modrinth on startup for newer releases. | Reload |
| `notifications.admin-update-notification` | `true` | Boolean | Notifies online admins on startup if an update is found. | Reload |
| `notifications.admin-update-notification-on-join` | `true` | Boolean | Notifies admins when they join the server if an update is available. | Reload |
| `startup.banner` | `true` | Boolean | Displays MineBridge ASCII banner in console on startup. | Restart |

---

## 5. File 2: messages.yml (Message Templates)

Defines user-facing text formatting for chat relay, player connection alerts, server status, deaths, and advancements. Supports Minecraft color codes (`&` or `§`) and Discord Markdown (`**bold**`, `*italic*`).

```yaml
chat:
  minecraft-to-discord: "{prefix}{player}{suffix} » {message}"
  minecraft-to-discord-webhook: "{message}"
  discord-to-minecraft: "&8[&bDiscord&8] &7{player}&8: &f{message}"

player:
  join: "🟢 **{player}** joined the server."
  leave: "🔴 **{player}** left the server."
  first-join: "🌟 Welcome **{player}** to the server for the first time!"
  server-status: "&7Server &8| &a{online}&7/&f{max} players online"
  player-list: "&7Online players (&f{online}&7/&f{max}&7): {players}"

deaths:
  player-kill: "&c☠ {victim} was slain by {killer}"
  mob-kill: "&c☠ {victim} was slain by {killer}"
  fall: "&c☠ {victim} fell to their death"
  lava: "&c☠ {victim} tried to swim in lava"
  fire: "&c☠ {victim} burned to death"
  drowning: "&c☠ {victim} drowned"
  void: "&c☠ {victim} fell out of the world"
  explosion: "&c☠ {victim} died in an explosion"
  environmental: "&c☠ {victim} died from {cause}"
  other: "&c☠ {victim} died"

advancements:
  normal: "&a✦ {player} has made the advancement [{title}]!"
  challenge: "&6🏆 {player} has completed the challenge [{title}]!"
```

| Key | Default | Description |
|---|---|---|
| `chat.minecraft-to-discord` | `"{prefix}{player}{suffix} » {message}"` | Outbound chat template for BOT mode. |
| `chat.minecraft-to-discord-webhook` | `"{message}"` | Outbound chat template for WEBHOOK and HYBRID modes (player identity is shown on webhook). |
| `chat.discord-to-minecraft` | `"&8[&bDiscord&8] &7{player}&8: &f{message}"` | Inbound chat template for BOT and HYBRID modes. |
| `player.join` | `"🟢 **{player}** joined the server."` | Join announcement template. |
| `player.leave` | `"🔴 **{player}** left the server."` | Leave announcement template. |
| `player.first-join` | `"🌟 Welcome **{player}** to the server for the first time!"` | First-time join welcome template. |
| `player.server-status` | `"&7Server &8\| &a{online}&7/&f{max} players online"` | Response for `/minebridge server`. |
| `player.player-list` | `"&7Online players (&f{online}&7/&f{max}&7): {players}"` | Response for `/minebridge players`. |
| `deaths.<category>` | In-game death templates | Broadcast format for categorized death causes. |
| `advancements.normal` | `"&a✦ {player} has made the advancement [{title}]!"` | Advancement broadcast template. |
| `advancements.challenge` | `"&6🏆 {player} has completed the challenge [{title}]!"` | Challenge broadcast template. |

---

## 6. File 3: events.yml (Event Routing & Embeds)

Manages Discord embed styling, channel overrides, and event category filters.

```yaml
player-events:
  enabled: true
  channel-id: ""
  join: true
  leave: true
  first-join: true
  embeds:
    enabled: true

deaths:
  enabled: true
  minecraft:
    enabled: true
    broadcast: true
  discord:
    enabled: true
    channel-id: ""
    embed: true
    title: "☠ Player death"
    description: "{message}"
    color: "#E74C3C"
  categories:
    player-kill: true
    mob-kill: true
    fall: true
    lava: true
    fire: true
    drowning: true
    void: true
    explosion: true
    environmental: true
    other: true

advancements:
  enabled: true
  minecraft:
    enabled: true
  discord:
    enabled: true
    channel-id: ""
    title: "ADVANCEMENT UNLOCKED"
    description: "{player} has unlocked {title}."
    challenge-title: "CHALLENGE COMPLETED"
    challenge-description: "{player} has completed {title}!"
    color: "#3498DB"
  challenges:
    enabled: true
  categories:
    story: true
    nether: true
    end: true
    adventure: true
    husbandry: true
    other: true

server-events:
  enabled: false
  channel-id: ""
  start: true
  stop: true
```

| Key | Default | Description |
|---|---|---|
| `player-events.enabled` | `true` | Toggle player join/leave event system. |
| `player-events.channel-id` | `""` | Channel override for player events (leave empty for primary channel). |
| `player-events.join` / `leave` / `first-join` | `true` | Individual toggles for each player event type. |
| `player-events.embeds.enabled` | `true` | Send player join/leave events as classic card embeds (`Player`/`Status` fields + footer); set `false` for plain-text alerts. |
| `deaths.discord.channel-id` | `""` | Channel override for death notifications (supports `${VAR}`). |
| `deaths.discord.embed` | `true` | Send death notifications as Discord embeds. |
| `deaths.discord.color` | `"#E74C3C"` | Sidebar hex color for death embeds (Crimson Red). |
| `deaths.categories.*` | `true` | Enable/disable individual death categories. |
| `advancements.discord.channel-id` | `""` | Channel override for advancement embeds (supports `${VAR}`). |
| `advancements.discord.color` | `"#3498DB"` | Optional embed color override; default `#3498DB` defers to category and challenge (`#F1C40F`) colors. |
| `advancements.challenges.enabled` | `true` | Toggle challenge advancement notifications (`#F1C40F`). |
| `advancements.categories.*` | `true` | Enable/disable individual advancement categories. |
| `server-events.enabled` | `false` | Master toggle for server online/offline notifications. |
| `server-events.channel-id` | `""` | Channel override for server lifecycle embeds. |
| `server-events.start` / `stop` | `true` | Toggles for `SERVER ONLINE` and `SERVER OFFLINE` embeds. |

---

## 7. File 4: advanced.yml (Advanced Technical Settings)

Contains cross-world routing, Markdown translation, webhook identity, and integration toggles.

```yaml
chat-routing:
  cross-world:
    mode: GLOBAL
    enabled-worlds: []

formatting:
  minecraft-to-discord:
    format-conversion: true
    allow-bold: true
    allow-italic: true
    allow-underline: true
    allow-strikethrough: true
    allow-obfuscated: true

  discord-to-minecraft:
    format-conversion: true
    allow-bold: true
    allow-italic: true
    allow-underline: true
    allow-strikethrough: true
    allow-code: true
    show-attachments: true

webhook:
  username: "{prefix}{player}"
  avatar-url: "https://mc-heads.net/avatar/{player}/100"

hybrid:
  event-delivery: WEBHOOK

bot-presence:
  status: online
  activity: playing
  text: "Minecraft"
  stream-url: ""

embeds:
  footer:
    text: ""
    icon-url: ""
    default-text: ""

integrations:
  luckperms:
    enabled: true
  vault:
    enabled: true
  essentials:
    enabled: true
  multiverse:
    enabled: true
  placeholderapi:
    enabled: true

migration:
  version: 1
```

| Key | Default | Description |
|---|---|---|
| `chat-routing.cross-world.mode` | `GLOBAL` | Cross-world chat scoping: `GLOBAL`, `PER_WORLD`, or `FILTERED`. |
| `chat-routing.cross-world.enabled-worlds` | `[]` | List of allowed world names when mode is `FILTERED`. |
| `formatting.minecraft-to-discord.*` | `true` | Toggles for converting `&`/`§` codes into Discord Markdown. |
| `formatting.discord-to-minecraft.*` | `true` | Toggles for converting Discord Markdown into Minecraft `§` codes. |
| `formatting.discord-to-minecraft.show-attachments` | `true` | Relays Discord upload file names (e.g. `[image.png]`) in Minecraft. |
| `webhook.username` | `"{prefix}{player}"` | Webhook author display name template. |
| `webhook.avatar-url` | `"https://mc-heads.net/avatar/{player}/100"` | Webhook skin avatar URL template (supports `{player}`, `{uuid}`, `{server}`; name-based default supports offline/cracked accounts). |
| `hybrid.event-delivery` | `WEBHOOK` | Transport for game event embeds in HYBRID mode: `WEBHOOK` or `BOT`. |
| `bot-presence.status` | `online` | Discord bot status in BOT/HYBRID modes: `online`, `idle`, `dnd`, `invisible`, or `offline`. |
| `bot-presence.activity` | `playing` | Bot activity type: `none`, `playing`, `watching`, `listening`, `competing`, or `streaming`. |
| `bot-presence.text` | `"Minecraft"` | Activity text (max 128 chars; supports `%online%`, `%max%`, `%server%`; player counts refresh every 60s). |
| `bot-presence.stream-url` | `""` | HTTP(S) stream URL (required when `activity` is `streaming`). |
| `embeds.footer.text` | `""` | Global embed footer text override (supports `{server}`). Empty by default. |
| `embeds.footer.icon-url` | `""` | Global embed footer icon URL. |
| `integrations.<plugin>.enabled` | `true` | Toggle detection for LuckPerms, Vault, Essentials, Multiverse, and PAPI. |

---

## 8. Complete Placeholder Reference Table

| Placeholder | Supported Contexts | Description |
|---|---|---|
| `{player}` | All templates, webhooks | Real Minecraft account username (`player.getName()`). Never spoofable. |
| `{nickname}` | Chat, player events, webhooks | EssentialsX nickname (strips formatting and tildes). Falls back to username. |
| `{display_name}` | Chat, player events | Player display name via Bukkit/Essentials. |
| `{message}` | Chat relay templates | Content of the chat message (sanitized and escaped). |
| `{timestamp}` | Chat and player templates | ISO-8601 formatted event timestamp. |
| `{server}` | All templates, embed footers | Configured server name from `server.name`. |
| `{prefix}` | Chat, player events, webhooks | Player group prefix from LuckPerms (or Vault fallback). |
| `{suffix}` | Chat, player events, webhooks | Player group suffix from LuckPerms (or Vault fallback). |
| `{world}` | Chat, player events, webhooks | Name of the Minecraft world where event occurred. |
| `{world_alias}` | Chat, player events, webhooks | Multiverse-Core world alias (falls back to world name). |
| `{uuid}` | Chat, webhooks | Player UUID string. |
| `{channel}` | Discord-to-Minecraft chat | Name of the Discord text channel where message originated. |
| `{username}` | Discord-to-Minecraft chat | Discord user's global account username. |
| `{online}` | Server status, player list | Count of currently online players. |
| `{max}` | Server status, player list | Maximum configured player capacity of the server. |
| `{players}` | Player list command | Comma-separated list of online player names. |
| `{victim}` | Death messages | Name of the player who died. |
| `{killer}` | Death messages | Name of the attacking entity or player. |
| `{cause}` | Death messages | Detailed cause of death. |
| `{title}` | Advancement messages | Name of the unlocked advancement or challenge. |
| `{description}` | Advancement messages | In-game description of the advancement. |
| `{category}` | Advancement messages | Category of advancement (`story`, `nether`, `end`, etc.). |
| `%...%` | Outgoing chat & webhook templates | Arbitrary PlaceholderAPI placeholders (evaluated on templates only). |

---

## 9. Practical Configuration Examples

### Example 1: Standard BOT Mode

Bidirectional chat synchronization with minimal DiscordSRV-style embeds:

**`plugins/MineBridge/config.yml`**:
```yaml
discord:
  mode: BOT
  bot-token: "${MINEBRIDGE_BOT_TOKEN}"
  channel-id: "123456789012345678"

features:
  chat-relay: true
  join-leave: true
  deaths: true
  advancements: true
  server-status: true
  player-list: true

server:
  name: "Survival SMP"

update-checker:
  enabled: true
```

---

### Example 2: Lightweight WEBHOOK Mode

High-performance outbound-only delivery without creating a bot application:

**`plugins/MineBridge/config.yml`**:
```yaml
discord:
  mode: WEBHOOK
  webhook:
    url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."

features:
  chat-relay: true
  join-leave: true
  deaths: true
  advancements: true
  server-status: true
  player-list: true

server:
  name: "Survival SMP"
```

---

### Example 3: Production HYBRID Mode

Best-of-both-worlds setup: player skin head avatars on Discord via Webhooks, with real-time inbound chat from Discord via Bot gateway:

**`plugins/MineBridge/config.yml`**:
```yaml
discord:
  mode: HYBRID
  bot-token: "${MINEBRIDGE_BOT_TOKEN}"
  channel-id: "123456789012345678"
  webhook:
    url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."

features:
  chat-relay: true
  join-leave: true
  deaths: true
  advancements: true
  server-status: true
  player-list: true

server:
  name: "Survival SMP"
```

**`plugins/MineBridge/advanced.yml`**:
```yaml
hybrid:
  event-delivery: WEBHOOK

webhook:
  username: "{prefix}{player}"
  avatar-url: "https://mc-heads.net/avatar/{player}/100"

bot-presence:
  status: dnd
  activity: watching
  text: "%online% players on %server%"
  stream-url: ""

formatting:
  minecraft-to-discord:
    format-conversion: true
    allow-bold: true
    allow-italic: true
    allow-underline: true
    allow-strikethrough: true
    allow-obfuscated: true

  discord-to-minecraft:
    format-conversion: true
    allow-bold: true
    allow-italic: true
    allow-underline: true
    allow-strikethrough: true
    allow-code: true
    show-attachments: true
```

---

## 10. Reloading Configuration Live

Apply configuration updates across all four files without restarting your Minecraft server:

```text
/minebridge reload
```
*(Or alias `/mb reload`)*

MineBridge validates the updated files in memory before committing changes. If any YAML syntax errors or invalid tokens are detected, the reload is aborted and existing services remain running untouched.

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
