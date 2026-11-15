
# MineBridge Features

MineBridge provides a collection of Minecraft-to-Discord integration features designed to keep your Minecraft community connected, informed, and engaged.

This page covers the main features available in **MineBridge v1.2.0** and explains how they work.

---

## 1. Chat Relay

Chat Relay connects Minecraft chat with your Discord server.

Messages sent by players in Minecraft can be forwarded to a configured Discord channel. Discord messages can also be relayed back into Minecraft.

**Features:**
- Minecraft-to-Discord messaging.
- Discord-to-Minecraft messaging.
- Customizable message formats.
- Player name formatting.
- Timestamp placeholders.

**Configuration:**

```yaml
features:
  chat-relay: true
```

**Message Placeholders:**

| Placeholder | Description |
|---|---|
| `{player}` | Player name |
| `{display_name}` | Player display name |
| `{username}` | Discord username |
| `{message}` | Message content |
| `{timestamp}` | UTC timestamp |

---

## 2. Player Join & Leave Notifications

Keep your Discord community informed whenever players connect to or disconnect from your Minecraft server.

**Features:**
- Player join notifications.
- Player leave notifications.
- Customizable notification messages.
- Discord embed-based event notifications.

**Configuration:**

```yaml
features:
  join-leave-notifications: true

discord-events:
  enabled: true
  embeds:
    enabled: true
  player-events:
    enabled: true
    join: true
    leave: true
```

---

## 3. First Join Notifications

MineBridge can announce when someone joins your Minecraft server for the first time.

This helps your Discord community recognize new players and welcome them.

**Features:**
- First-time player announcements.
- Discord notifications.
- Configurable event channel.
- Embed-based notifications.

**Configuration:**

```yaml
discord-events:
  player-events:
    first-join: true
```

---

## 4. Death Notifications

MineBridge tracks player deaths and can broadcast death announcements to Minecraft and Discord.

Death notifications support different death categories, allowing administrators to customize which events are announced.

**Supported Categories:**

| Category | Description |
|---|---|
| Player Kill | Death caused by another player |
| Mob Kill | Death caused by a mob |
| Fall | Fall damage |
| Lava | Lava-related death |
| Fire | Fire-related death |
| Drowning | Drowning |
| Void | Falling into the void |
| Explosion | Explosion damage |
| Environmental | Other environmental deaths |
| Other | Unclassified deaths |

**Features:**
- Minecraft death announcements.
- Discord death notifications.
- Discord embed support.
- Customizable death messages.
- Individual category toggles.

**Configuration:**

```yaml
death-messages:
  enabled: true
  minecraft:
    enabled: true
    broadcast: true
  discord:
    enabled: true
    embed: true
```

---

## 5. Advancements & Challenges

MineBridge announces Minecraft advancement progress to your Discord community.

Players can share their achievements without manually posting screenshots or messages.

**Features:**
- Advancement announcements.
- Challenge completion announcements.
- Minecraft announcements.
- Discord notifications.
- Customizable messages and embed formatting.
- Advancement category controls.

**Supported Categories:**
- Story
- Nether
- End
- Adventure
- Husbandry
- Other

**Configuration:**

```yaml
achievements:
  enabled: true
  minecraft:
    enabled: true
  discord:
    enabled: true
  challenges:
    enabled: true
```

---

## 6. Discord Embed Notifications

MineBridge supports structured Discord embeds for supported server events.

Embeds provide a cleaner and more organized way to display information than plain text messages.

**Features:**
- Custom embed titles.
- Custom descriptions.
- Configurable embed colors.
- Event-specific channels.
- Customizable footer text.

**Configuration:**

```yaml
discord-events:
  enabled: true
  embeds:
    enabled: true
    footer: "MineBridge | Minecraft Events"
```

---

## 7. Server Status

Administrators can enable server status reporting to display the current number of online players.

The status message supports configurable formatting.

**Available Placeholders:**

| Placeholder | Description |
|---|---|
| `{online}` | Current online player count |
| `{max}` | Maximum player capacity |

**Configuration:**

```yaml
features:
  server-status: true
```

---

## 8. Online Player List

MineBridge supports player-list messages that display who is currently online.

**Available Placeholders:**

| Placeholder | Description |
|---|---|
| `{online}` | Number of online players |
| `{max}` | Maximum player capacity |
| `{players}` | Online player names |

**Configuration:**

```yaml
features:
  player-list: true
```

---

## 9. Configurable Notifications

MineBridge is designed to give server administrators control over how events are communicated.

Administrators can customize:
- Notification messages.
- Event categories.
- Discord channel IDs.
- Embed titles and descriptions.
- Embed colors.
- Feature availability.

Most settings can be managed through the generated `config.yml` file.

---

## 10. Compatibility

MineBridge is designed for compatible Minecraft Java Edition servers using supported Bukkit-based server platforms.

Check the [Compatibility](Compatibility) page for supported server platforms and Java requirements.

---

## Need Help?

If you encounter problems configuring MineBridge, visit:

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Commands & Permissions](Commands-and-Permissions)
- [Troubleshooting](Troubleshooting)

**Project Links:**

- [GitHub Repository](https://github.com/aridrochatterjee/Minebridge)
- [Modrinth](https://modrinth.com/plugin/minebridge)

---

*MineBridge — Connecting Minecraft communities with Discord.*
