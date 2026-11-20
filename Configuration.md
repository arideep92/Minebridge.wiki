# Configuration Guide

MineBridge provides a flexible YAML-based configuration system that allows server administrators to customize Discord integration, chat synchronization, player notifications, death messages, achievements and gameplay events.

All configuration options are managed through `config.yml`, which is generated when MineBridge starts for the first time.

---

## Table of Contents

1. [Discord Connection and Integration Modes](#1-discord-connection-and-integration-modes)
   - [1.1 Integration Modes](#11-integration-modes)
   - [1.2 BOT Mode Configuration](#12-bot-mode-configuration)
   - [1.3 WEBHOOK Mode Configuration](#13-webhook-mode-configuration)
   - [1.4 Embed Footer Customization](#14-embed-footer-customization)
2. [Server Settings](#2-server-settings)
3. [Message Formatting](#3-message-formatting)
   - [3.1 Minecraft to Discord](#31-minecraft-to-discord)
   - [3.2 Discord to Minecraft](#32-discord-to-minecraft)
   - [3.3 Player Join and Leave Messages](#33-player-join-and-leave-messages)
   - [3.4 Server Status and Player List](#34-server-status-and-player-list)
4. [Feature Toggles](#4-feature-toggles)
5. [Update Checker](#5-update-checker)
6. [Death Messages](#6-death-messages)
7. [Achievements and Challenges](#7-achievements-and-challenges)
8. [Discord Events](#8-discord-events)
9. [Placeholder Reference](#9-placeholder-reference)
10. [Security Best Practices](#10-security-best-practices)

---

## 1. Discord Connection and Integration Modes

The `discord` section defines how MineBridge connects to Discord. Starting in version 1.3.0, MineBridge supports two mutually exclusive integration modes: **BOT** and **WEBHOOK**.

### 1.1 Integration Modes

Set the active integration mode using `discord.mode`:

```yaml
discord:
  mode: BOT # Options: BOT or WEBHOOK (case-insensitive, default: BOT)
```

| Mode | Gateway Connection | Directionality | Requirements |
|---|---|---|---|
| `BOT` | JDA 5 Gateway | Bidirectional (Minecraft ↔ Discord) | Discord bot application, bot token, Message Content Intent, channel ID |
| `WEBHOOK` | HTTP Webhook (OkHttp) | Outbound only (Minecraft → Discord) | Discord webhook URL |

> [!IMPORTANT]
> MineBridge supports exactly two modes: `BOT` and `WEBHOOK`. There is no hybrid mode. Webhook mode is strictly outbound and cannot receive messages from Discord.

### 1.2 BOT Mode Configuration

In `BOT` mode, MineBridge establishes a persistent gateway connection using JDA. This mode enables two-way chat synchronization and sends rich embeds for server events.

```yaml
discord:
  mode: BOT
  bot-token: ""
  channel-id: ""
```

| Option | Description |
|---|---|
| `mode` | Integration mode: `BOT` |
| `bot-token` | Discord bot authentication token |
| `channel-id` | 17–20 digit Discord Snowflake channel ID for the main relay channel |

#### Bot Token Configuration

MineBridge supports the `MINEBRIDGE_BOT_TOKEN` environment variable. In production, we recommend using an environment variable instead of storing the token in `config.yml`:

```bash
export MINEBRIDGE_BOT_TOKEN="YOUR_BOT_TOKEN"
```

If `MINEBRIDGE_BOT_TOKEN` is set, it takes precedence over `discord.bot-token`.

### 1.3 WEBHOOK Mode Configuration

In `WEBHOOK` mode, MineBridge uses Discord webhooks to deliver chat messages, player joins/leaves, deaths, and advancements via asynchronous HTTP requests. No bot application, bot token, or gateway connection is required.

```yaml
discord:
  mode: WEBHOOK
  webhook:
    url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."
    username: "{player}"
    avatar-url: "https://mc-heads.net/avatar/{player}/100"
```

| Option | Default | Description |
|---|---|---|
| `url` | `""` | Full HTTPS Discord webhook URL (required in WEBHOOK mode) |
| `username` | `"{player}"` | Author display name for webhook messages. Supports `{player}`, `{server}`, and `{prefix}` |
| `avatar-url` | `""` | Author avatar icon URL for webhook messages. Supports `{player}`, `{server}`, and `{prefix}` |

#### Configuring the Webhook URL

1. In your Discord server, open the text channel where you want messages to appear.
2. Go to **Channel Settings** → **Integrations** → **Webhooks**.
3. Click **New Webhook**, give it a name, and click **Copy Webhook URL**.
4. Paste the URL into `discord.webhook.url`. The URL must start with `https://` and point to `discord.com` or `discordapp.com`.

#### Webhook Username and Avatar Behavior

- **Chat messages**: When `username` is set to `"{player}"`, MineBridge displays the Minecraft player's name as the message author. When `avatar-url` is configured (for example, `https://mc-heads.net/avatar/{player}/100`), Discord displays the player's skin head as the avatar.
- **Event embeds**: For system and event embeds (such as join/leave, death, and advancement embeds) where no single player is the message author, if `username` is `"{player}"`, MineBridge automatically falls back to the configured server name (`server.name`). If `avatar-url` contains `{player}`, it is cleared for system embeds so the webhook's default Discord avatar is used instead.

#### Outbound Delivery and Rate Limiting

Webhook delivery is asynchronous and managed through a bounded FIFO queue (capacity 100). MineBridge automatically handles Discord HTTP 429 rate limits by parsing `Retry-After` headers and JSON `retry_after` payloads, applying exponential backoff and up to 3 retry attempts.

### 1.4 Embed Footer Customization

MineBridge allows global customization of the footer text and icon URL on Discord event embeds in both `BOT` and `WEBHOOK` modes:

```yaml
discord:
  embed:
    footer:
      text: "{server} Events"
      icon-url: "https://example.com/server-icon.png"
```

| Option | Default | Description |
|---|---|---|
| `text` | `""` | Custom embed footer text. Supports the `{server}` placeholder. Falls back to `discord-events.embeds.footer` if left blank. |
| `icon-url` | `""` | Optional HTTP(S) URL for the footer icon image. |

If `discord.embed.footer.text` is left blank, MineBridge falls back to the legacy `discord-events.embeds.footer` setting, which defaults to `"MineBridge | Minecraft Events"`.

---

## 2. Server Settings

The `server` section configures metadata used across templates, webhook author names, and embed footers:

```yaml
server:
  name: "Minecraft Server"
```

| Option | Default | Description |
|---|---|---|
| `name` | `"Minecraft Server"` | Server name substituted into `{server}` placeholders throughout MineBridge |

---

## 3. Message Formatting

MineBridge allows administrators to customize all message templates through the `messages` section.

### 3.1 Minecraft to Discord

Controls how Minecraft chat messages appear in Discord:

```yaml
messages:
  minecraft-to-discord: "**{player}**: {message}"
```

Available placeholders:

| Placeholder | Description |
|---|---|
| `{player}` | Minecraft player name |
| `{message}` | Chat message content |
| `{timestamp}` | UTC ISO-8601 timestamp |
| `{server}` | Server name configured in `server.name` |
| `{prefix}` | Player prefix resolved from LuckPerms |

#### Optional LuckPerms Prefix Integration

MineBridge includes a built-in soft dependency on **LuckPerms 5.x**. When LuckPerms is installed and active, `{prefix}` resolves the player's group prefix:

```yaml
messages:
  minecraft-to-discord: "{prefix}**{player}**: {message}"
```

- **Non-blocking lookup**: Prefix data is retrieved directly from LuckPerms' in-memory cache and never performs blocking database or network I/O on the main server thread.
- **Graceful fallback**: LuckPerms is completely optional. If LuckPerms is not installed, disabled, or if the player has no prefix, `{prefix}` resolves safely to an empty string (`""`).

### 3.2 Discord to Minecraft

Controls how Discord messages appear inside Minecraft:

```yaml
messages:
  discord-to-minecraft: "&9[Discord] &f{player}: {message}"
```

Available placeholders:

| Placeholder | Description |
|---|---|
| `{player}` | Player display name |
| `{display_name}` | Discord display name |
| `{username}` | Discord username |
| `{message}` | Discord message content |
| `{timestamp}` | UTC ISO-8601 timestamp |

> [!NOTE]
> Discord-to-Minecraft relay is only active in **BOT** mode. In **WEBHOOK** mode, inbound Discord messages are not received.

### 3.3 Player Join and Leave Messages

Customize player connection notifications:

```yaml
messages:
  player-join: "🟢 **{player}** joined the server."
  player-leave: "🔴 **{player}** left the server."
```

Available placeholders:

| Placeholder | Description |
|---|---|
| `{player}` | Player name |
| `{timestamp}` | UTC ISO-8601 timestamp |
| `{server}` | Server name configured in `server.name` |
| `{prefix}` | Player prefix resolved from LuckPerms |

### 3.4 Server Status and Player List

Templates used by the `/minebridge server` and `/minebridge players` commands:

```yaml
messages:
  server-status: "&7Server &8| &a{online}&7/&f{max} players online"
  player-list: "&7Online players (&f{online}&7/&f{max}&7): {players}"
```

Available placeholders:

| Placeholder | Supported In | Description |
|---|---|---|
| `{online}` | `server-status`, `player-list` | Current number of online players |
| `{max}` | `server-status`, `player-list` | Maximum player capacity |
| `{players}` | `player-list` | Comma-separated list of online player names |
| `{server}` | `server-status`, `player-list` | Server name configured in `server.name` |

---

## 4. Feature Toggles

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
| `chat-relay` | `true` | Chat synchronization (two-way in BOT mode, outbound-only in WEBHOOK mode) |
| `join-leave-notifications` | `true` | Player join, leave, and first-join notifications |
| `server-status` | `true` | Enables the `/minebridge server` command |
| `player-list` | `true` | Enables the `/minebridge players` command |

---

## 5. Update Checker

The `update-checker` section controls automated release checking on Modrinth:

```yaml
update-checker:
  enabled: true
```

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Enables Modrinth update checking on server startup |

- **Default state**: Enabled by default (`true`).
- **Startup check**: Performs an asynchronous, non-blocking check against the public Modrinth API (`api.modrinth.com`) once during server startup.
- **No periodic polling**: MineBridge never polls for updates periodically in the background, keeping network usage minimal.
- **Disabling**: Setting `enabled: false` completely disables the startup update check and silences all update notifications.

---

## 6. Death Messages

MineBridge provides configurable death notifications for Minecraft chat and Discord embeds.

### 6.1 Main Settings

```yaml
death-messages:
  enabled: true
```

### 6.2 Minecraft Notifications

```yaml
minecraft:
  enabled: true
  broadcast: true
```

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Enables Minecraft in-game death messages |
| `broadcast` | `true` | Broadcasts death message to all online players |

### 6.3 Discord Notifications

```yaml
discord:
  enabled: true
  channel-id: ""
  embed: true
  title: "☠ Player death"
  description: "{message}\nCategory: {category}\nCause: {cause}"
  color: "#D32F2F"
```

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Enables Discord death notifications |
| `channel-id` | `""` | Dedicated Discord channel ID for death embeds in BOT mode (blank uses `discord.channel-id`). In WEBHOOK mode, notifications are sent to `discord.webhook.url`. |
| `embed` | `true` | Formats notifications as rich Discord embeds |
| `title` | `"☠ Player death"` | Embed title. Supports `{victim}`, `{killer}`, `{cause}`, `{category}`, `{server}`, `{prefix}` |
| `description` | `"{message}\nCategory: {category}\nCause: {cause}"` | Embed description. Supports `{victim}`, `{killer}`, `{cause}`, `{category}`, `{message}`, `{server}`, `{prefix}` |
| `color` | `"#D32F2F"` | Six-digit hexadecimal color string for the embed accent border |

### 6.4 Death Categories

Toggle announcements for individual death categories:

```yaml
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
```

### 6.5 Custom Death Messages

Customize the in-game and embed replacement messages:

```yaml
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

Available placeholders in death message templates: `{victim}`, `{killer}`, `{cause}`, `{category}`, `{server}`, `{prefix}`.

---

## 7. Achievements and Challenges

MineBridge announces advancement and challenge progress to Minecraft and Discord.

### 7.1 Main Settings

```yaml
achievements:
  enabled: true
```

### 7.2 Minecraft Notifications

```yaml
minecraft:
  enabled: true
```

### 7.3 Discord Notifications

```yaml
discord:
  enabled: true
  channel-id: ""
  title: "ADVANCEMENT UNLOCKED"
  description: "{player} has unlocked {title}.\n{description}"
  challenge-title: "CHALLENGE COMPLETED"
  challenge-description: "{player} has completed {title}!\n{description}"
  color: "#2196F3"
```

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Enables Discord achievement notifications |
| `channel-id` | `""` | Dedicated Discord channel ID for achievement embeds in BOT mode. In WEBHOOK mode, notifications are sent to `discord.webhook.url`. |
| `title` | `"ADVANCEMENT UNLOCKED"` | Embed title for normal advancements |
| `description` | `"{player} has unlocked {title}.\n{description}"` | Embed description for normal advancements |
| `challenge-title` | `"CHALLENGE COMPLETED"` | Embed title for challenge advancements |
| `challenge-description` | `"{player} has completed {title}!\n{description}"` | Embed description for challenge advancements |
| `color` | `"#2196F3"` | Hexadecimal color code for the embed accent border |

Available placeholders in achievement embed titles and descriptions: `{player}`, `{title}`, `{description}`, `{category}`, `{challenge}`, `{server}`, `{prefix}`.

### 7.4 Challenge Settings & Categories

```yaml
challenges:
  enabled: true

categories:
  story: true
  nether: true
  end: true
  adventure: true
  husbandry: true
  other: true
```

### 7.5 Custom Achievement Messages

```yaml
messages:
  normal: "&a✦ {player} has made the advancement [{title}]!"
  challenge: "&6🏆 {player} has completed the challenge [{title}]!"
```

Available placeholders: `{player}`, `{title}`, `{description}`, `{category}`, `{challenge}`, `{server}`, `{prefix}`.

---

## 8. Discord Events

The `discord-events` section provides routing and filtering for events delivered to Discord:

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

- In `BOT` mode, individual `channel-id` fields route specific event types to dedicated Discord channels. Leaving a `channel-id` blank defaults to `discord.channel-id`.
- In `WEBHOOK` mode, all enabled event notifications are delivered through the configured `discord.webhook.url`.
- `embeds.footer` defines the default footer string used when `discord.embed.footer.text` is not set.

---

## 9. Placeholder Reference

The following table lists all supported placeholders across MineBridge configuration templates:

| Placeholder | Description | Supported In |
|---|---|---|
| `{player}` | Minecraft player username or Discord sender name | `minecraft-to-discord`, `discord-to-minecraft`, `player-join`, `player-leave`, `achievements`, `discord.webhook.username`, `discord.webhook.avatar-url` |
| `{display_name}` | Discord member server display name | `discord-to-minecraft` |
| `{username}` | Discord user account username | `discord-to-minecraft` |
| `{message}` | Chat or event message content | `minecraft-to-discord`, `discord-to-minecraft`, `death-messages.discord.description` |
| `{timestamp}` | UTC ISO-8601 formatted timestamp | `minecraft-to-discord`, `discord-to-minecraft`, `player-join`, `player-leave` |
| `{online}` | Number of currently connected players | `server-status`, `player-list` |
| `{max}` | Server player capacity | `server-status`, `player-list` |
| `{players}` | Comma-separated online player name list | `player-list` |
| `{victim}` | Player who died | `death-messages` (messages, title, description) |
| `{killer}` | Player or mob responsible for the death | `death-messages` (messages, title, description) |
| `{cause}` | Cause of death description | `death-messages` (messages, title, description) |
| `{category}` | Event category name | `death-messages`, `achievements` |
| `{title}` | Advancement or challenge title | `achievements` (messages, titles, descriptions) |
| `{description}` | Advancement description | `achievements` (descriptions) |
| `{challenge}` | Challenge completion indicator | `achievements` (messages, titles, descriptions) |
| `{server}` | Configured server name (`server.name`) | `minecraft-to-discord`, `player-join`, `player-leave`, `server-status`, `player-list`, `death-messages`, `achievements`, `discord.embed.footer.text`, `discord.webhook.username`, `discord.webhook.avatar-url` |
| `{prefix}` | LuckPerms group prefix (or empty string if unavailable) | `minecraft-to-discord`, `player-join`, `player-leave`, `death-messages`, `achievements`, `discord.webhook.username`, `discord.webhook.avatar-url` |

> [!NOTE]
> Placeholders are strictly validated against their allowed fields during configuration loading. Unsupported placeholders or malformed braces will prevent configuration commit.

---

## 10. Security Best Practices

Follow these essential security recommendations:

1. **Protect your credentials**: Never share your Discord bot token or Discord webhook URL publicly.
2. **Treat webhook URLs as secrets**: Discord webhook URLs contain an embedded authentication token (`https://discord.com/api/webhooks/<id>/<token>`). Anyone with this URL can post messages to your channel without additional authentication.
3. **Never commit secrets to version control**: Keep `config.yml` private and add it to `.gitignore` if using Git.
4. **Prefer environment variables**: Use `MINEBRIDGE_BOT_TOKEN` for production deployments instead of hardcoding tokens in configuration files.
5. **Least privilege**: Grant your Discord bot only the permissions it needs (**View Channel**, **Send Messages**, **Embed Links**, and **Read Message History**).
6. **Built-in secret masking**: MineBridge automatically scrubs bot tokens and webhook URLs in server logs, stack traces, and `/minebridge status` output.

---

## Need Help?

If you experience configuration issues:

- Verify YAML formatting and indentation (use two spaces, no tabs).
- Run `/minebridge reload` to view validation errors in console.
- Check that `discord.mode` is set to either `BOT` or `WEBHOOK`.
- Verify channel Snowflake IDs and webhook URLs.

For further assistance, visit the [Troubleshooting](Troubleshooting) page.

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/aridrochatterjee/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
