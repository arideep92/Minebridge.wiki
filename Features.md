# MineBridge Features

MineBridge provides a comprehensive collection of Minecraft-to-Discord integration features designed to keep your Minecraft community connected, informed, and engaged.

This page covers the features available in **MineBridge v1.3.0** and explains how they work.

---

## 1. Dual Integration Modes

MineBridge supports two distinct, mutually exclusive integration architectures: **BOT Mode** and **WEBHOOK Mode**.

### 1.1 BOT Mode (Bidirectional Sync)

In `BOT` mode, MineBridge connects to Discord's Gateway API using JDA 5.

- **Bidirectional chat relay**: Players in Minecraft can chat with members in Discord and vice versa.
- **Event embeds**: Rich Discord embeds for player joins/leaves, first joins, deaths, and advancements.
- **Dedicated channels**: Individual event types can route to separate Discord text channels via channel IDs.
- **Requirements**: Requires a Discord bot application, a bot token (`discord.bot-token` or `MINEBRIDGE_BOT_TOKEN`), **Message Content Intent** enabled in the Discord Developer Portal, and channel permissions (**View Channel**, **Send Messages**, **Embed Links**).

### 1.2 WEBHOOK Mode (Lightweight Outbound Relay)

In `WEBHOOK` mode, MineBridge delivers chat and event notifications using Discord Webhooks over asynchronous HTTP requests (OkHttp).

- **Outbound-only**: Relays Minecraft chat, joins/leaves, deaths, and advancements into Discord. Does not require a bot account, bot token, or gateway connection.
- **No bot setup required**: Administrators simply generate a webhook URL in their Discord channel settings.
- **Customizable appearance**: Messages can display player usernames and player skin head avatars via `{player}` placeholders.
- **Non-receptive**: Discord messages cannot be relayed back into Minecraft in webhook mode. If two-way synchronization is needed, use `BOT` mode.

```yaml
discord:
  mode: WEBHOOK
  webhook:
    url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."
    username: "{player}"
    avatar-url: "https://mc-heads.net/avatar/{player}/100"
```

---

## 2. Chat Relay

Chat Relay connects in-game Minecraft chat with your Discord community.

- **Minecraft to Discord**: In-game player chat is formatted and forwarded to Discord in both `BOT` and `WEBHOOK` modes.
- **Discord to Minecraft**: Discord chat messages are forwarded into Minecraft server chat (`BOT` mode only).
- **Template customization**: Message formatting is fully customizable using `{player}`, `{message}`, `{timestamp}`, `{server}`, and `{prefix}` placeholders.
- **Markdown sanitization**: MineBridge automatically escapes mass mentions (`@everyone`, `@here`) and user formatting to prevent chat exploits.

**Configuration:**

```yaml
features:
  chat-relay: true

messages:
  minecraft-to-discord: "{prefix}**{player}**: {message}"
  discord-to-minecraft: "&9[Discord] &f{player}: {message}"
```

---

## 3. Webhook Delivery & Rate Limiting

In `WEBHOOK` mode, MineBridge features a resilient delivery pipeline designed for high-traffic servers:

- **Asynchronous HTTP dispatch**: Webhook requests run on a dedicated daemon worker thread (`MineBridge-WebhookWorker`) without impacting the Minecraft main thread.
- **Bounded FIFO queue**: Messages are queued in a bounded FIFO buffer (capacity 100) to protect server memory during traffic bursts or network latency.
- **Discord HTTP 429 rate limit backoff**: When Discord signals a rate limit, MineBridge inspects the HTTP `Retry-After` header and JSON `retry_after` payload, suspends outgoing dispatch until the deadline expires, and retries queued messages (up to 3 attempts).
- **Dropped message accounting**: Overflowed or rejected messages are tracked with an atomic counter and reported in `/minebridge status`.
- **Secret masking**: Webhook URLs contain sensitive tokens. MineBridge automatically sanitizes them in logs, console warnings, and status outputs (`https://discord.com/api/webhooks/<id>/********`).

---

## 4. Optional LuckPerms Integration

MineBridge includes a built-in soft dependency on [LuckPerms](https://luckperms.net/) (v5.x):

- **Player prefix placeholder (`{prefix}`)**: Include player group prefixes in chat templates, join/leave messages, death announcements, and webhook usernames.
- **Strictly non-blocking**: Prefixes are read directly from LuckPerms' cached in-memory metadata (`user.getCachedData().getMetaData().getPrefix()`). MineBridge never performs blocking database or network lookups on the server thread.
- **Zero hard dependency**: MineBridge operates fully without LuckPerms installed. If LuckPerms is absent, disabled, or if a player has no assigned prefix, `{prefix}` gracefully resolves to an empty string (`""`).

**Example template:**

```yaml
messages:
  minecraft-to-discord: "{prefix}**{player}**: {message}"
```

---

## 5. Player Join & Leave Notifications

Keep your Discord community updated as players enter and leave the server:

- **Join notifications**: Announces when a player connects.
- **Leave notifications**: Announces when a player disconnects.
- **First join welcome**: Special notification when a player joins the server for the first time.
- **Discord embeds**: Formatted with distinct accent colors (Join: green, Leave: gray, First Join: purple) and player status fields.
- **Placeholders**: Supports `{player}`, `{timestamp}`, `{server}`, and `{prefix}`.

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
    first-join: true
```

---

## 6. Death Notifications

MineBridge detects player deaths and broadcasts detailed announcements to Minecraft and Discord:

- **Category-specific classification**: Deaths are classified into distinct categories (player kill, mob kill, fall, lava, fire, drowning, void, explosion, environmental, other).
- **Customizable messages**: Each category supports tailored text templates with `{victim}`, `{killer}`, `{cause}`, `{category}`, `{server}`, and `{prefix}`.
- **Discord death embeds**: Outbound embeds include custom title, description, and color accent (`#D32F2F`), with structured fields for victim, killer, and cause.
- **Suppression of duplicates**: Vanilla death messages are replaced to avoid duplicate chat lines.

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
    color: "#D32F2F"
```

---

## 7. Advancements & Challenges

Celebrate player accomplishments by relaying advancement and challenge progress to Discord:

- **Advancement announcements**: Relays standard story, nether, end, adventure, and husbandry advancements.
- **Challenge completion**: Distinguishes major challenge completions with custom titles and gold accent formatting (`#F9A825`).
- **Category filtering**: Enable or disable specific advancement categories independently.
- **Discord embeds**: Displays player name, advancement title, category, and challenge type.
- **Placeholders**: Supports `{player}`, `{title}`, `{description}`, `{category}`, `{challenge}`, `{server}`, and `{prefix}`.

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

## 8. Discord Embeds & Footer Customization

MineBridge provides structured embeds for all supported server events across both `BOT` and `WEBHOOK` modes:

- **Custom footer text**: Set custom footer text using `discord.embed.footer.text`, supporting the `{server}` placeholder.
- **Custom footer icon**: Provide an optional HTTP(S) image URL (`discord.embed.footer.icon-url`) to display your server icon alongside the footer.
- **Event-specific accent colors**: Join (`#43A047`), Leave (`#757575`), First Join (`#8E44AD`), Advancement (`#2196F3`), Challenge (`#F9A825`), and Death (`#D32F2F`).
- **Mention protection**: Outbound embeds disable parsed mentions to prevent unwanted user tagging.

**Configuration:**

```yaml
discord:
  embed:
    footer:
      text: "{server} Events"
      icon-url: "https://example.com/icon.png"

server:
  name: "Survival SMP"
```

---

## 9. Server Status & Online Player Commands

MineBridge includes built-in commands for checking player counts and server activity:

- **/minebridge server**: Displays the current online player count and maximum player capacity.
- **/minebridge players**: Displays a formatted list of currently connected players.
- **Placeholders**: `{online}`, `{max}`, `{server}`, and `{players}`.

**Configuration:**

```yaml
features:
  server-status: true
  player-list: true

messages:
  server-status: "&7Server &8| &a{online}&7/&f{max} players online"
  player-list: "&7Online players (&f{online}&7/&f{max}&7): {players}"
```

---

## 10. Lifecycle Management & In-Place Reload

MineBridge includes a centralized lifecycle manager (`LifecycleManager`) for operational reliability:

- **In-place reload (`/minebridge reload`)**: Revalidates and applies configuration changes dynamically without unregistering Bukkit event listeners or causing event leaks.
- **Mode switching**: Seamlessly transition between `BOT` and `WEBHOOK` modes at runtime. Switching stops the previous integration and initializes the new service.
- **Mode-aware status reporting (`/minebridge status`)**: Inspect active integration health, destination validity, queue metrics, dropped counts, and LuckPerms status at a glance.

---

## 11. Modrinth Update Checker

MineBridge features an automated release checker powered by the public Modrinth API:

- **Stable release verification**: Checks Modrinth (`api.modrinth.com`) once during plugin startup for newer stable, listed MineBridge releases using semantic version comparison. Unlisted, draft, or pre-release versions are ignored.
- **Console logging**: Outputs clear diagnostic logging to the server console during initialization:
  - Checking progress when an update check begins (`Checking for updates on Modrinth...`).
  - Up-to-date confirmation when running the latest version (`MineBridge is up to date (vX.Y.Z).`).
  - Update-available notifications with release version and Modrinth download link when a newer release is published.
  - Failure diagnostics if the Modrinth API is unreachable, timed out, or returns an error. An update-check failure never halts or delays plugin startup.
- **Administrator notifications**: When a newer release is detected, online players with the `minebridge.admin` permission receive in-game notification messages with the latest version and download URL. Administrators who join later will also receive the notification upon connecting.
- **Ordinary player exclusion**: Regular players without the `minebridge.admin` permission strictly never receive update notifications.
- **No periodic update checks**: Checks are executed strictly once on startup; MineBridge does not run periodic background checks.

**Configuration:**

```yaml
update-checker:
  enabled: true
```

---

## Need Help?

For configuration instructions, installation guides, and troubleshooting:

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Commands & Permissions](Commands-and-Permissions)
- [Compatibility](Compatibility)
- [Troubleshooting](Troubleshooting)

**Project Links:**

- [GitHub Repository](https://github.com/aridrochatterjee/Minebridge)
- [Modrinth](https://modrinth.com/plugin/minebridge)

---

*MineBridge — Connecting Minecraft communities with Discord.*
