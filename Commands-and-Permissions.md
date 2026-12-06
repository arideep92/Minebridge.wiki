# Commands & Permissions

MineBridge provides an administrative and player command interface under `/minebridge` and its shorter alias `/mb`.

---

## Table of Contents

1. [Command Overview](#command-overview)
2. [Available Commands](#available-commands)
3. [Command Details](#command-details)
   - [3.1 /minebridge help](#31-minebridge-help)
   - [3.2 /minebridge status](#32-minebridge-status)
   - [3.3 /minebridge server](#33-minebridge-server)
   - [3.4 /minebridge players](#34-minebridge-players)
   - [3.5 /minebridge reload](#35-minebridge-reload)
4. [Command Alias](#command-alias)
5. [Permissions](#permissions)
6. [Usage Examples](#usage-examples)
7. [Additional Information](#additional-information)

---

## Command Overview

| Property | Value |
|---|---|
| Main command | `/minebridge` |
| Alias | `/mb` |
| Administrative permission | `minebridge.admin` |
| Default access | OP |
| Version documented | 1.4.3 |

---

## Available Commands

MineBridge declares the following subcommands:

| Command | Permission | Description |
|---|---|---|
| `/minebridge help` | None | Displays available commands tailored to user permissions and enabled features |
| `/minebridge status` | None | Shows mode-aware integration health, gateway/webhook states, queue metrics, and uptime |
| `/minebridge server` | None | Displays online player count and server capacity (controlled by `features.server-status`) |
| `/minebridge players` | None | Displays list of online player names (controlled by `features.player-list`) |
| `/minebridge reload` | `minebridge.admin` (OP) | Validates modular configuration, smoothly transitions services, and commits changes live |

### Command Syntax

```text
/minebridge <help|status|server|players|reload>
```

---

## Command Details

### 3.1 /minebridge help

Displays the command usage menu listing available subcommands. The displayed list adapts dynamically: if the sender lacks `minebridge.admin` or if `server` / `players` subcommands are toggled off in `config.yml`, those commands are hidden from the menu.

```text
/minebridge help
```

---

### 3.2 /minebridge status

Displays real-time, mode-aware diagnostics for the active MineBridge integration.

```text
/minebridge status
```

The output adapts dynamically based on whether MineBridge is running in **BOT**, **WEBHOOK**, or **HYBRID** mode.

#### BOT Mode Status Output

When `discord.mode` is set to `BOT`, `/minebridge status` reports:

```text
MineBridge Status:
Mode: BOT
Discord: CONNECTED
Configured channel: Available
Outgoing queue: 0/100
Outgoing dropped: 0
LuckPerms: Available
Plugin uptime: 2h 15m 30s
Chat relay: Enabled
Join/leave notifications: Enabled
```

- **Discord**: Connection state of the JDA gateway:
  - `CONNECTED` (green): Bot is logged in and gateway connection is active.
  - `CONNECTING`: Bot is negotiating connection with Discord gateway.
  - `INVALID_CONFIGURATION`: Missing or placeholder bot token. The plugin remains active to allow `/mb reload`.
  - `NOT_STARTED`: Bot service has not been initialized.
  - `STOPPED`: Bot service was gracefully stopped.
  - `FAILED`: Bot connection encountered an unrecoverable gateway error (e.g. invalid token, missing Message Content intent).
- **Configured channel**: Reports `Available` if the primary Discord text channel (`discord.channel-id`) is accessible and writable, or `Unavailable` if missing or permissions are insufficient.

#### WEBHOOK Mode Status Output

When `discord.mode` is set to `WEBHOOK`, `/minebridge status` reports:

```text
MineBridge Status:
Mode: WEBHOOK
Webhook status: READY
Webhook destination: Valid
Outgoing queue: 0/100
Outgoing dropped: 0
LuckPerms: Available
Plugin uptime: 2h 15m 30s
Chat relay: Enabled
Join/leave notifications: Enabled
```

- **Webhook status**: Current state of the webhook service:
  - `READY` (green): Webhook background worker is running and ready to dispatch payloads.
  - `INVALID_CONFIGURATION`: Missing or empty webhook URL.
  - `INVALID_WEBHOOK`: Webhook URL is malformed or not an HTTPS Discord endpoint.
  - `NOT_STARTED`: Webhook worker has not started.
  - `STOPPED`: Webhook worker was stopped.
- **Webhook destination**: Reports `Valid` if the webhook URL has a valid HTTPS Discord format, or `Invalid / Unconfigured` if missing or malformed.

#### HYBRID Mode Status Output

When `discord.mode` is set to `HYBRID`, `/minebridge status` reports dual-state diagnostics for both the Discord Bot gateway and the Webhook worker:

```text
MineBridge Status:
Mode: HYBRID
Discord bot: CONNECTED
Configured channel: Available
Webhook status: READY
Webhook destination: Valid
Outgoing queue: 0/100
Outgoing dropped: 0
LuckPerms: Available
Plugin uptime: 2h 15m 30s
Chat relay: Enabled
Join/leave notifications: Enabled
```

- **Discord bot**: Connection state of the inbound JDA gateway (`CONNECTED`, `CONNECTING`, `INVALID_CONFIGURATION`, etc.).
- **Configured channel**: Reports whether the inbound Discord text channel is accessible (`Available` or `Unavailable`).
- **Webhook status**: State of the outbound webhook worker (`READY`, `INVALID_CONFIGURATION`, `INVALID_WEBHOOK`, or `STOPPED`).
- **Webhook destination**: Format validity of outbound webhook endpoint (`Valid` or `Invalid / Unconfigured`).

#### Shared Status Metrics

- **Outgoing queue**: Current buffer fill level and queue capacity (`<size>/100`).
- **Outgoing dropped**: Total count of messages dropped due to queue overflow, shutdown, or rate-limiting.
- **LuckPerms**: Reports `Available` if LuckPerms is installed and accessible, or `Unavailable` if absent. (Other integrations like Vault, EssentialsX, Multiverse-Core, and PlaceholderAPI are initialized at startup and reported in the console).
- **Plugin uptime**: Formatted time elapsed since MineBridge initialized (`Xd Xh Xm Xs`).
- **Chat relay**: Status of in-game chat synchronization (`Enabled` or `Disabled`).
- **Join/leave notifications**: Status of player connection events (`Enabled` or `Disabled`).

> [!NOTE]
> `/minebridge status` is safe to run publicly; it strictly scrubs sensitive information and never exposes bot tokens or webhook URLs.

---

### 3.3 /minebridge server

Displays current online player counts and maximum server capacity formatted according to `player.server-status` in `messages.yml`.

```text
/minebridge server
```

Can be toggled via `features.server-status` in `config.yml`. If disabled, non-admin senders receive a message stating the command is disabled.

---

### 3.4 /minebridge players

Displays the list of currently connected players formatted according to `player.player-list` in `messages.yml`.

```text
/minebridge players
```

Can be toggled via `features.player-list` in `config.yml`. If disabled, non-admin senders receive a message stating the command is disabled.

---

### 3.5 /minebridge reload

Validates modular configuration candidate in memory and reloads settings live without restarting the Minecraft server. Requires the `minebridge.admin` permission (OP by default).

```text
/minebridge reload
```

#### First-Boot Recovery

In MineBridge v1.4.3, missing credentials at startup cause the plugin to enter the `INVALID_CONFIGURATION` state rather than disabling itself. When you add your bot token or webhook URL to `config.yml`, running `/minebridge reload` validates the configuration and immediately starts the active services. Integration toggles under `integrations.*.enabled` (including LuckPerms availability in `/mb status`) also update dynamically on reload.

#### Seamless Mode Transitions

`/minebridge reload` supports live runtime transitions between all 9 mode combinations:
- `BOT <-> WEBHOOK`
- `BOT <-> HYBRID`
- `WEBHOOK <-> HYBRID`
- `BOT <-> BOT`, `WEBHOOK <-> WEBHOOK`, `HYBRID <-> HYBRID`

Existing sessions and background workers are safely terminated before target services initialize, preventing duplicate message dispatch or listener leaks.

> [!WARNING]
> While MineBridge reloads without restarting the Minecraft server, **zero message interruption cannot be guaranteed** during reloads or mode transitions if chat occurs mid-transition while workers are re-binding.

---

## Command Alias

MineBridge provides the `/mb` shortcut alias for all commands:

```text
/mb help
/mb status
/mb server
/mb players
/mb reload
```

---

## Permissions

MineBridge declares the following administrative permission node in `plugin.yml`:

### `minebridge.admin`

| Property | Value |
|---|---|
| Permission | `minebridge.admin` |
| Description | Allows administration, reloading, and viewing update notifications |
| Default | OP |

### Update Checker Notifications

Online players possessing `minebridge.admin` receive in-game chat notifications when a newer stable release of MineBridge is detected on Modrinth:
- On plugin startup (`notifications.admin-update-notification: true`).
- When an administrator joins the server (`notifications.admin-update-notification-on-join: true`).

Ordinary players do not receive update alerts.

### Granting Permissions

To grant administrative access using LuckPerms:

```text
/lp group admin permission set minebridge.admin true
```

To grant permission to an individual player:

```text
/lp user <player> permission set minebridge.admin true
```

---

## Usage Examples

Display command help:
```text
/minebridge help
```

Check integration health and queue diagnostics:
```text
/minebridge status
```

View server capacity:
```text
/minebridge server
```

View online player list:
```text
/minebridge players
```

Reload configuration and apply mode changes:
```text
/minebridge reload
```

---

## Additional Information

- Commands and permissions are declared in `plugin.yml`.
- Subcommands provide tab-completion according to the sender's permission level and enabled features.
- For configuration instructions, see the [Configuration Guide](Configuration).
- For installation instructions, see the [Installation Guide](Installation).
- For troubleshooting common issues, see the [Troubleshooting Guide](Troubleshooting).

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
