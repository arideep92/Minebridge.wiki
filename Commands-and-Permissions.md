
# Commands & Permissions

MineBridge provides an administrative command interface for managing its Minecraft and Discord integration.
All commands can be accessed through `/minebridge` or its shorter alias `/mb`.

## Table of Contents

1. [Command Overview](#command-overview)
2. [Available Commands](#available-commands)
3. [Command Alias](#command-alias)
4. [Permissions](#permissions)
5. [Usage Examples](#usage-examples)

---
## Command Overview

| Property | Value |
|---|---|
| Main command | `/minebridge` |
| Alias | `/mb` |
| Permission | `minebridge.admin` |
| Default access | OP |
| Version documented | 1.2.0 |

## Available Commands

MineBridge declares the following subcommands:

| Command | Description |
|---|---|
| `/minebridge help` | Help information |
| `/minebridge status` | Status information |
| `/minebridge server` | Server-related information |
| `/minebridge players` | Player-related information |
| `/minebridge reload` | Configuration reload |

### Command Syntax

```text
/minebridge <help|status|server|players|reload>
```

## Command Alias

MineBridge supports the `/mb` alias.

All commands can also be accessed using this shorter format.

Examples:

```text
/mb help
/mb status
/mb server
/mb players
/mb reload
```

## Permissions

MineBridge declares the following permission node:

### `minebridge.admin`

| Property | Value |
|---|---|
| Permission | `minebridge.admin` |
| Description | Allows management of MineBridge |
| Default | OP |

This permission is intended for server administrators.

### Granting Permission

Using a permissions management plugin such as LuckPerms:

```text
/lp group admin permission set minebridge.admin true
```

To grant access to an individual player:

```text
/lp user <player> permission set minebridge.admin true
```

## Usage Examples

Display command help:

```text
/minebridge help
```

Check integration status:

```text
/minebridge status
```

View server information:

```text
/minebridge server
```

View online player information:

```text
/minebridge players
```

Reload MineBridge:

```text
/minebridge reload
```

---

## Additional Information

- Commands are registered through MineBridge's `plugin.yml`.
- `/mb` is an alias for `/minebridge`.
- The declared default permission level is OP.

For configuration instructions, see the [Configuration Guide](Configuration).

For installation instructions, see the [Installation Guide](Installation).

---

**MineBridge | Minecraft × Discord Integration**
