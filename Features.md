<html><head></head><body><h1><span><span>MineBridge Features</span></span></h1><p><span><span>MineBridge provides a collection of Minecraft-to-Discord integration features designed to keep your Minecraft community connected, informed, and engaged.</span></span></p><p><span><span>This page covers the main features available in MineBridge v1.2.0 and explains how they work.</span></span></p><div><hr></div><h2><span><span>1. Chat Relay</span></span></h2><p><span><span>Chat Relay connects Minecraft chat with your Discord server.</span></span></p><p><span><span>Messages sent by players in Minecraft can be forwarded to a configured Discord channel. Discord messages can also be relayed back into Minecraft.</span></span></p><p><strong><span><span>Features:</span></span></strong></p><ul><li><p><span><span>Minecraft-to-Discord messaging.</span></span></p></li><li><p><span><span>Discord-to-Minecraft messaging.</span></span></p></li><li><p><span><span>Customizable message formats.</span></span></p></li><li><p><span><span>Player name formatting.</span></span></p></li><li><p><span><span>Timestamp placeholders.</span></span></p></li></ul><p><strong><span><span>Configuration:</span></span></strong></p><pre><code><span><span>features:
  chat-relay: true</span></span></code></pre><p><strong><span><span>Message placeholders:</span></span></strong></p>
Placeholder | Description
-- | --
{player} | Player name
{display_name} | Player display name
{username} | Discord username
{message} | Message content
{timestamp} | UTC timestamp

<p><strong><span><span>Configuration:</span></span></strong></p><pre><code><span><span>features:
  player-list: true</span></span></code></pre><div><hr></div><h2><span><span>9. Configurable Notifications</span></span></h2><p><span><span>MineBridge is designed to give server administrators control over how events are communicated.</span></span></p><p><span><span>Administrators can customize:</span></span></p><ul><li><p><span><span>Notification messages.</span></span></p></li><li><p><span><span>Event categories.</span></span></p></li><li><p><span><span>Discord channel IDs.</span></span></p></li><li><p><span><span>Embed titles and descriptions.</span></span></p></li><li><p><span><span>Embed colors.</span></span></p></li><li><p><span><span>Feature availability.</span></span></p></li></ul><p><span><span>Most settings can be managed through the generated </span></span><code><span><span>config.yml</span></span></code><span><span> file.</span></span></p><div><hr></div><h2><span><span>Compatibility</span></span></h2><p><span><span>MineBridge is designed for compatible Minecraft Java Edition servers using supported Bukkit-based server platforms.</span></span></p><p><span><span>Check the </span></span><a href="app://-/Compatibility"><span><span>Compatibility</span></span></a><span><span> page for supported server platforms and Java requirements.</span></span></p><div><hr></div><h2><span><span>Need Help?</span></span></h2><p><span><span>If you encounter problems configuring MineBridge, visit:</span></span></p><ul><li><p><a href="app://-/Installation"><span><span>Installation Guide</span></span></a></p></li><li><p><a href="app://-/Configuration"><span><span>Configuration Guide</span></span></a></p></li><li><p><a href="app://-/Commands-and-Permissions"><span><span>Commands &amp; Permissions</span></span></a></p></li><li><p><a href="app://-/Troubleshooting"><span><span>Troubleshooting</span></span></a></p></li></ul><p><strong><span><span>Project Links:</span></span></strong></p><ul><li><p><span><span>[GitHub Repository](</span></span><a href="https://github.com/aridrochatte"><span><span>https://github.com/aridrochatte</span></span></a><span><span> rjee/Minebridge)</span></span></p></li><li><p><a href="https://modrinth.com/plugin/minebridge"><span><span>Modrinth</span></span></a></p></li></ul><div><hr></div><p><em><span><span>MineBridge — Connecting Minecraft communities with Discord.</span></span></em></p></body></html># MineBridge Features

MineBridge provides a collection of Minecraft-to-Discord integration features designed to keep your Minecraft community connected, informed, and engaged.

This page covers the main features available in MineBridge v1.2.0 and explains how they work.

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

**Message placeholders:**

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

**Supported categories:**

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

**Supported categories:**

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

**Available placeholders:**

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

**Available placeholders:**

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

## [Compatibility](app://-/Compatibility)

MineBridge is designed for compatible Minecraft Java Edition servers using supported Bukkit-based server platforms.

Check the [Compatibility](Compatibility) page for supported server platforms and Java requirements.

---

## Need Help?

If you encounter problems configuring MineBridge, visit:

- [[Installation Guide](app://-/Installation)](Installation)
- [[Configuration Guide](app://-/Configuration)](Configuration)
- [[Commands & Permissions](app://-/Commands-and-Permissions)](Commands-and-Permissions)
- [[Troubleshooting](app://-/Troubleshooting)](Troubleshooting)

**Project Links:**

- [GitHub Repository](https://github.com/aridrochatte rjee/Minebridge)
- [[Modrinth](https://modrinth.com/plugin/minebridge)](https://modrinth.com/plugin/minebridge)

---

*MineBridge — Connecting Minecraft communities with Discord.*