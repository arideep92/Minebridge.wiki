# Configuration Guide

MineBridge provides a flexible YAML-based configuration system that allows server administrators to customize Discord integration, chat synchronization, cross-world scoping, player notifications, death messages, achievements, and third-party integrations.

All configuration options are managed through `config.yml`, which is automatically generated when MineBridge starts for the first time.

---

## Table of Contents

1. [Discord Connection & Integration Modes](#1-discord-connection--integration-modes)
   - [1.1 Integration Modes](#11-integration-modes)
   - [1.2 BOT Mode Configuration](#12-bot-mode-configuration)
   - [1.3 WEBHOOK Mode Configuration](#13-webhook-mode-configuration)
   - [1.4 Embed Footer Customization](#14-embed-footer-customization)
2. [Server Settings](#2-server-settings)
3. [Cross-World Chat Scoping](#3-cross-world-chat-scoping)
4. [Message Formatting & Placeholders](#4-message-formatting--placeholders)
   - [4.1 Minecraft to Discord](#41-minecraft-to-discord)
   - [4.2 Discord to Minecraft](#42-discord-to-minecraft)
   - [4.3 Player Join and Leave Messages](#43-player-join-and-leave-messages)
   - [4.4 Server Status and Player List](#44-server-status-and-player-list)
5. [Feature Toggles](#5-feature-toggles)
6. [Update Checker](#6-update-checker)
7. [Death Messages](#7-death-messages)
8. [Achievements and Challenges](#8-achievements-and-challenges)
9. [Discord Events](#9-discord-events)
10. [Placeholder Reference](#10-placeholder-reference)
11. [Security Best Practices](#11-security-best-practices)
12. [Practical Configuration Examples](#12-practical-configuration-examples)

---

## 1. Discord Connection & Integration Modes

The `discord` section defines how MineBridge connects to Discord. MineBridge supports two mutually exclusive integration modes: **BOT** and **WEBHOOK**.

### 1.1 Integration Modes

Set the active integration mode using `discord.mode`:

```yaml
discord:
  mode: BOT # Options: BOT or WEBHOOK (case-insensitive, default: BOT)
```

| Mode | Transport | Directionality | Requirements |
|---|---|---|---|
| `BOT` | JDA 5 Gateway | Bidirectional (Minecraft ↔ Discord) | Discord bot application, bot token, Message Content Intent, channel ID |
| `WEBHOOK` | HTTP Webhook (OkHttp) | Outbound only (Minecraft → Discord) | Discord webhook URL |

> [!IMPORTANT]
> MineBridge supports exactly two modes: `BOT` and `WEBHOOK`. There is no hybrid mode. Webhook mode is strictly outbound and cannot receive messages from Discord.

### 1.2 BOT Mode Configuration

In `BOT` mode, MineBridge establishes a persistent gateway connection using JDA.

```yaml
discord:
  mode: BOT
  bot-token: ""
  channel-id: ""
```

| Option | Type | Default | Description |
|---|---|---|---|
| `mode` | String | `BOT` | Active integration mode (`BOT` or `WEBHOOK`). |
| `bot-token` | String | `""` | Discord bot authentication token. |
| `channel-id` | String | `""` | 17–20 digit Discord Snowflake channel ID for the primary relay channel. |

#### Environment Variable Support
In production environments, we recommend setting the `MINEBRIDGE_BOT_TOKEN` environment variable rather than hardcoding tokens into `config.yml`:

```bash
export MINEBRIDGE_BOT_TOKEN="YOUR_BOT_TOKEN"
```
If defined, `MINEBRIDGE_BOT_TOKEN` takes precedence over `discord.bot-token`.

### 1.3 WEBHOOK Mode Configuration

In `WEBHOOK` mode, MineBridge delivers chat and event notifications using asynchronous HTTP webhooks via OkHttp.

```yaml
discord:
  mode: WEBHOOK
  webhook:
    url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."
    username: "{prefix}{player}"
    avatar-url: "https://mc-heads.net/avatar/{player}/100"
```

| Option | Type | Default | Description |
|---|---|---|---|
| `url` | String | `""` | Full HTTPS Discord webhook URL (required in WEBHOOK mode). |
| `username` | String | `"{prefix}{player}"` | Webhook message author name. Supports `{player}`, `{nickname}`, `{prefix}`, `{suffix}`, `{world}`, `{world_alias}`, `{server}`, and PAPI `%...%`. |
| `avatar-url` | String | `""` | Webhook author avatar URL. Supports `{player}` and PAPI `%...%`. |

#### Fallback Behavior on System Embeds
For system and event embeds (joins, leaves, deaths, advancements):
- If `username` is `"{player}"` or `"{prefix}{player}"`, MineBridge automatically falls back to the configured server name (`server.name`).
- If `avatar-url` contains `{player}`, it is cleared for system embeds so the webhook's default Discord avatar icon is displayed.

### 1.4 Embed Footer Customization

MineBridge provides global footer customization for all event embeds in both `BOT` and `WEBHOOK` modes:

```yaml
discord:
  embed:
    footer:
      text: "{server} Events"
      icon-url: "https://example.com/icon.png"
```

| Option | Default | Description |
|---|---|---|
| `text` | `""` | Embed footer text. Supports `{server}`. If blank, falls back to `discord-events.embeds.footer`. |
| `icon-url` | `""` | Optional HTTP/HTTPS URL for the footer icon image. |

---

## 2. Server Settings

Configures global server metadata:

```yaml
server:
  name: "Minecraft Server"
```

| Option | Default | Description |
|---|---|---|
| `name` | `"Minecraft Server"` | Server name substituted into `{server}` placeholders across message templates, webhook author names, and embed footers. |

---

## 3. Cross-World Chat Scoping

Multi-world servers can customize chat relay scope using the `chat.cross-world` section:

```yaml
chat:
  cross-world:
    mode: GLOBAL # GLOBAL, PER_WORLD, or FILTERED
    enabled-worlds:
      - "world"
      - "world_nether"
      - "world_the_end"
```

| Option | Default | Description |
|---|---|---|
| `mode` | `GLOBAL` | Cross-world chat relay mode: `GLOBAL`, `PER_WORLD`, or `FILTERED`. |
| `enabled-worlds` | `[]` | List of allowed world names when `mode` is `FILTERED`. |

### Mode Details:
1. **`GLOBAL` (Default)**:
   - Forwards messages only if they are delivered to **all online players** across the server (`recipients.containsAll(onlinePlayers)`).
   - If in-game chat is scoped to a single world while players are online in other worlds, it is treated as non-global and filtered out.
2. **`PER_WORLD`**:
   - Forwards messages if they are delivered publicly to **all online players in the sender's current world**.
   - Preserves strict privacy: channel messages delivered to only a subset of players in that world (e.g. party or local proximity chat) are still rejected.
3. **`FILTERED`**:
   - Forwards messages only if the sender is currently in one of the worlds listed in `enabled-worlds`.
   - Messages from unlisted worlds (staff worlds, builder plots, minigames) are rejected.

---

## 4. Message Formatting & Placeholders

### 4.1 Minecraft to Discord

Controls how Minecraft chat messages appear in Discord:

```yaml
messages:
  minecraft-to-discord: "{prefix}**{player}**{suffix}: {message}"
```

**Allowed Placeholders:**
- `{player}` — Genuine Minecraft account username (`player.getName()`).
- `{nickname}` — EssentialsX nickname (falls back to display name or username).
- `{display_name}` — Player display name.
- `{message}` — User chat message content.
- `{timestamp}` — UTC ISO-8601 timestamp.
- `{server}` — Configured server name (`server.name`).
- `{prefix}` — LuckPerms group prefix (or Vault Chat fallback).
- `{suffix}` — LuckPerms group suffix (or Vault Chat fallback).
- `{world}` — Bukkit world name.
- `{world_alias}` — Multiverse-Core world alias (falls back to world name).
- `%...%` — PlaceholderAPI placeholders (expanded if installed).

> [!TIP]
> MineBridge formats `{prefix}` with a trailing space and `{suffix}` with a leading space automatically. If a player has no prefix or suffix, MineBridge cleans up the spacing so extra whitespace is never displayed.

### 4.2 Discord to Minecraft

Controls how Discord messages appear inside Minecraft (`BOT` mode only):

```yaml
messages:
  discord-to-minecraft: "&9[Discord] &f{player}: {message}"
```

**Allowed Placeholders:**
- `{player}` — Discord sender username or server nickname.
- `{display_name}` — Discord server display name.
- `{username}` — Discord account username.
- `{message}` — Discord message text.
- `{timestamp}` — UTC ISO-8601 timestamp.
- `{server}` — Configured server name.
- `{prefix}` — Bot prefix.

### 4.3 Player Join and Leave Messages

```yaml
messages:
  player-join: "🟢 **{player}** joined the server."
  player-leave: "🔴 **{player}** left the server."
```

**Allowed Placeholders:**
- `{player}`, `{nickname}`, `{display_name}`, `{timestamp}`, `{server}`, `{prefix}`, `{suffix}`, `{world}`, `{world_alias}`.

### 4.4 Server Status and Player List

Templates used by `/minebridge server` and `/minebridge players`:

```yaml
messages:
  server-status: "&7Server &8| &a{online}&7/&f{max} players online"
  player-list: "&7Online players (&f{online}&7/&f{max}&7): {players}"
```

**Allowed Placeholders:**
- `server-status`: `{online}`, `{max}`, `{server}`.
- `player-list`: `{online}`, `{max}`, `{players}`, `{server}`.

---

## 5. Feature Toggles

The `features` section enables or disables individual MineBridge subsystems:

```yaml
features:
  chat-relay: true
  join-leave-notifications: true
  server-status: true
  player-list: true
```

| Option | Default | Description |
|---|---|---|
| `chat-relay` | `true` | Chat synchronization (two-way in BOT mode, outbound-only in WEBHOOK mode). |
| `join-leave-notifications` | `true` | Player join, leave, and first-join notifications. |
| `server-status` | `true` | Enables the `/minebridge server` command. |
| `player-list` | `true` | Enables the `/minebridge players` command. |

---

## 6. Update Checker

Controls automated release checks on Modrinth:

```yaml
update-checker:
  enabled: true
```

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Enables Modrinth update checking on server startup. |

- **Startup Execution**: Queries the public Modrinth API (`api.modrinth.com`) once during startup.
- **No Periodic Polling**: MineBridge does not run recurring background checks.
- **Disabling**: Setting `enabled: false` completely disables update checking and notifications.

---

## 7. Death Messages

Configures in-game broadcasts and Discord death embeds:

```yaml
death-messages:
  enabled: true

  minecraft:
    enabled: true
    broadcast: true

  discord:
    enabled: true
    channel-id: ""
    embed: true
    title: "☠ Player death"
    description: "{message}\nCategory: {category}\nCause: {cause}"
    color: "#D32F2F"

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

  messages:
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
```

- In `BOT` mode, `channel-id` directs death embeds to a specific channel (blank uses `discord.channel-id`). In `WEBHOOK` mode, embeds route to `discord.webhook.url`.
- Supported placeholders in death messages and embed titles/descriptions: `{victim}`, `{killer}`, `{cause}`, `{category}`, `{server}`, `{prefix}` (and `{message}` in embed description).

---

## 8. Achievements and Challenges

Configures advancement and challenge notifications:

```yaml
achievements:
  enabled: true

  minecraft:
    enabled: true

  discord:
    enabled: true
    channel-id: ""
    title: "ADVANCEMENT UNLOCKED"
    description: "{player} has unlocked {title}.\n{description}"
    challenge-title: "CHALLENGE COMPLETED"
    challenge-description: "{player} has completed {title}!\n{description}"
    color: "#2196F3"

  challenges:
    enabled: true

  categories:
    story: true
    nether: true
    end: true
    adventure: true
    husbandry: true
    other: true

  messages:
    normal: "&a✦ {player} has made the advancement [{title}]!"
    challenge: "&6🏆 {player} has completed the challenge [{title}]!"
```

- Supported placeholders: `{player}`, `{title}`, `{description}`, `{category}`, `{challenge}`, `{server}`, `{prefix}`.

---

## 9. Discord Events

Configures event filtering and channel routing:

```yaml
discord-events:
  enabled: true

  embeds:
    enabled: true
    footer: "MineBridge | Minecraft Events"

  player-events:
    enabled: true
    channel-id: ""
    join: true
    leave: true
    first-join: true

  achievements:
    enabled: true
    channel-id: ""
    story: true
    nether: true
    end: true
    adventure: true
    husbandry: true
    challenges: true

  deaths:
    enabled: true
    channel-id: ""
    player-kill: true
    mob-kill: true
    environmental: true
```

---

## 10. Placeholder Reference

The following table summarizes all supported placeholders across MineBridge templates:

| Placeholder | Description | Supported In |
|---|---|---|
| `{player}` | Genuine Minecraft account username (`player.getName()`) | `minecraft-to-discord`, `player-join`, `player-leave`, `achievements`, `discord.webhook.username`, `discord.webhook.avatar-url` |
| `{nickname}` | EssentialsX nickname (fallback to display/real name) | `minecraft-to-discord`, `player-join`, `player-leave`, `discord.webhook.username` |
| `{display_name}` | Player display name or Discord nickname | `minecraft-to-discord`, `discord-to-minecraft`, `player-join`, `player-leave` |
| `{username}` | Discord account username | `discord-to-minecraft` |
| `{message}` | Chat or event message content | `minecraft-to-discord`, `discord-to-minecraft`, `death-messages.discord.description` |
| `{timestamp}` | UTC ISO-8601 formatted timestamp | `minecraft-to-discord`, `discord-to-minecraft`, `player-join`, `player-leave` |
| `{server}` | Configured server name (`server.name`) | All templates, embed footers, and webhook usernames |
| `{prefix}` | LuckPerms group prefix (or Vault Chat fallback) | `minecraft-to-discord`, `player-join`, `player-leave`, `death-messages`, `achievements`, `discord.webhook.username` |
| `{suffix}` | LuckPerms group suffix (or Vault Chat fallback) | `minecraft-to-discord`, `player-join`, `player-leave`, `discord.webhook.username` |
| `{world}` | Bukkit world name (`world.getName()`) | `minecraft-to-discord`, `player-join`, `player-leave`, `discord.webhook.username` |
| `{world_alias}` | Multiverse-Core world alias (or world name fallback) | `minecraft-to-discord`, `player-join`, `player-leave`, `discord.webhook.username` |
| `%...%` | PlaceholderAPI placeholders | `minecraft-to-discord`, `discord.webhook.username`, `discord.webhook.avatar-url` |
| `{online}` | Connected player count | `server-status`, `player-list` |
| `{max}` | Maximum server capacity | `server-status`, `player-list` |
| `{players}` | Comma-separated online player list | `player-list` |
| `{victim}` | Player who died | `death-messages` |
| `{killer}` | Entity responsible for death | `death-messages` |
| `{cause}` | Cause of death description | `death-messages` |
| `{category}` | Event category name | `death-messages`, `achievements` |
| `{title}` | Advancement/challenge title | `achievements` |
| `{description}` | Advancement description | `achievements` |
| `{challenge}` | Challenge completion indicator | `achievements` |

---

## 11. Security Best Practices

1. **Keep Tokens & Webhooks Secret**: Never commit `config.yml` containing real tokens or webhook URLs to public Git repositories.
2. **Use Environment Variables**: Prefer `export MINEBRIDGE_BOT_TOKEN="token"` in production.
3. **PlaceholderAPI Security**: MineBridge strictly evaluates PlaceholderAPI only on administrator-defined configuration templates *prior* to message insertion. Player chat messages (`{message}`) are **never** evaluated by PlaceholderAPI, preventing placeholder injection attacks.
4. **Identity Integrity**: `{player}` is strictly tied to `player.getName()` to prevent nickname spoofing in Discord logs and moderation.

---

## 12. Practical Configuration Examples

### Example 1: Standard Survival SMP (BOT Mode with LuckPerms & EssentialsX)

```yaml
discord:
  mode: BOT
  bot-token: "YOUR_BOT_TOKEN"
  channel-id: "123456789012345678"
  embed:
    footer:
      text: "Survival SMP • {server}"
      icon-url: "https://example.com/logo.png"

server:
  name: "Survival SMP"

chat:
  cross-world:
    mode: GLOBAL

messages:
  minecraft-to-discord: "{prefix}**{player}**{suffix}: {message}"
  discord-to-minecraft: "&9[Discord] &f{player}: {message}"
```

### Example 2: Outbound Webhook Setup with Player Head Avatars

```yaml
discord:
  mode: WEBHOOK
  webhook:
    url: "https://discord.com/api/webhooks/123456789012345678/abcdefg..."
    username: "{prefix}{player}"
    avatar-url: "https://mc-heads.net/avatar/{player}/100"

server:
  name: "Vanilla Survival"

chat:
  cross-world:
    mode: GLOBAL
```

### Example 3: Multi-World Network with Multiverse-Core Scoping

```yaml
discord:
  mode: BOT
  bot-token: "YOUR_BOT_TOKEN"
  channel-id: "123456789012345678"

server:
  name: "MultiWorld Network"

chat:
  cross-world:
    mode: FILTERED
    enabled-worlds:
      - "survival"
      - "survival_nether"
      - "survival_the_end"

messages:
  minecraft-to-discord: "&7[{world_alias}] {prefix}**{player}**{suffix}: {message}"
```
