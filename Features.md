# MineBridge Features

MineBridge provides a comprehensive suite of Minecraft-to-Discord integration features designed to keep your community connected, informed, and secure.

This page documents all features and architectural subsystems available in **MineBridge v1.3.1**.

---

## 1. Dual Integration Modes

MineBridge supports two mutually exclusive, production-grade integration architectures: **BOT Mode** and **WEBHOOK Mode**.

### 1.1 BOT Mode (Bidirectional Sync)

In `BOT` mode, MineBridge connects to Discord's Gateway API using JDA 5.

- **Bidirectional chat synchronization**: Real-time two-way communication between Minecraft server chat and Discord text channels.
- **Rich event embeds**: Formatted Discord embeds for player joins/leaves, first-time joins, deaths, and advancements.
- **Dedicated event routing**: Route player events, deaths, and advancements to independent Discord text channels.
- **Requirements**: Requires a Discord bot application, a valid bot token (`discord.bot-token` or `MINEBRIDGE_BOT_TOKEN`), **Message Content Intent** enabled in the Discord Developer Portal, and channel permissions (`View Channel`, `Send Messages`, `Embed Links`, `Read Message History`).

### 1.2 WEBHOOK Mode (Lightweight Outbound Relay)

In `WEBHOOK` mode, MineBridge delivers chat and event notifications using asynchronous HTTP webhooks via OkHttp.

- **Outbound-only**: Relays Minecraft chat, joins/leaves, deaths, and advancements into Discord.
- **No bot application required**: Administrators simply generate a Discord webhook URL in their channel settings.
- **Zero gateway overhead**: Operates without persistent WebSocket gateway threads or privileged Discord intents.
- **Customizable identity**: Dynamically formats the webhook username and avatar URL per message using `{player}`, `{prefix}`, and `{server}` placeholders (e.g. displaying player heads).
- **Non-receptive**: Discord messages cannot be received into Minecraft in webhook mode. If bidirectional communication is required, use `BOT` mode.

```yaml
discord:
  mode: WEBHOOK
  webhook:
    url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."
    username: "{prefix}{player}"
    avatar-url: "https://mc-heads.net/avatar/{player}/100"
```

---

## 2. Fail-Safe Startup & Resilient Lifecycle

MineBridge is engineered with a decoupled startup architecture ensuring server stability under all configuration states:

```
Server Starts
     │
     ▼
Save Default config.yml (if missing)
     │
     ▼
Register Commands (/mb) & Minecraft Event Handlers
     │
     ▼
Validate Candidate Configuration
     ├── Valid Credentials ───► Start Discord Gateway / Webhook Worker ───► CONNECTED / READY
     └── Missing Credentials ─► Log Actionable Warning ──────────────────► INVALID_CONFIGURATION
                                      │
                                      ▼
                        Plugin Remains 100% Active!
                        Minecraft features stay functional
                        Admins configure config.yml & run /mb reload
```

- **Automatic Configuration Generation**: Automatically generates a well-commented `config.yml` on first boot if missing.
- **Never Disables on Missing Credentials**: In v1.3.1, missing or empty Discord credentials will **never** disable the plugin or crash the server. Minecraft-side event handling, commands (`/mb`), and third-party hooks initialize immediately while reporting `INVALID_CONFIGURATION`.
- **Live Recovery via `/mb reload`**: Administrators can enter credentials post-startup and execute `/minebridge reload` (or `/mb reload`). MineBridge validates the candidate configuration, initializes the Discord gateway or webhook worker, and transitions live to active status without restarting the server.
- **Leak-Free Mode Switching**: Switching between `BOT` and `WEBHOOK` modes via `/mb reload` terminates previous background executors and gateway sessions cleanly without leaking duplicate threads or Bukkit event listeners.

---

## 3. Strict Global Chat Synchronization & Privacy Protection

MineBridge enforces strict global-chat-only relay to ensure that private player communications never leak into Discord.

### Multi-Stage Classification Pipeline (`ChatClassifier`)

Incoming chat events pass through a multi-stage classification pipeline that **fails closed** on any ambiguity:

1. **Private Commands**: Excludes commands such as `/msg`, `/tell`, `/whisper`, `/w`, `/r`, `/reply`, `/pm`, `/dm`, `/t`, `/emsg`, etc.
2. **Channel Shortcuts**: Excludes message prefixes targeting specific channels (`@p`, `@f`, `@t`, `@g`, `@s`, `@a`, `!`, `#`).
3. **Channel Tags**: Excludes messages or event formats containing bracketed channel tags (e.g. `[Party]`, `[Faction]`, `[Team]`, `[Guild]`, `[Staff]`, `[StaffChat]`, `[AdminChat]`, `[Local]`, `[Town]`, `[Nation]`, `[Clan]`, `[Alliance]`).
4. **Sender Metadata**: Checks player metadata keys (`channel`, `active_channel`, `chat_channel`, `chat_mode`, `towny_chat_channel`, `current_channel`) to reject senders in active private or restricted channels.
5. **Audience & Recipient Verification**: Genuine public global chat must be delivered to all online players. MineBridge compares the event's recipient list against all connected players (`recipients.containsAll(onlinePlayers)`). If a message targets only a subset of online players, it is classified as private/restricted and rejected.
6. **Cancelled Events**: Registered at `EventPriority.MONITOR` with `ignoreCancelled = true`, ensuring cancelled chat events are never forwarded.
7. **System & NPC Messages**: Rejects Citizens NPCs (`NPC` metadata), offline/null senders, command blocks, and server console dispatches.

---

## 4. Cross-World Chat Scoping

Multi-world servers can customize chat relay scope using the `chat.cross-world` configuration:

```yaml
chat:
  cross-world:
    mode: GLOBAL # GLOBAL, PER_WORLD, or FILTERED
    enabled-worlds:
      - "world"
      - "world_nether"
      - "world_the_end"
```

| Mode | Behavior | Audience Validation |
|---|---|---|
| `GLOBAL` (Default) | Relays chat only if it is public across the **entire server**. | Requires recipients to include all online players across all worlds (`recipients.containsAll(onlinePlayers)`). If chat is restricted to one world, it is filtered out as local chat. |
| `PER_WORLD` | Relays chat if it is public to **all players in the sender's current world**. | Verifies recipients include all online players in the sender's world (`recipients.containsAll(worldPlayers)`). Still excludes private/subset channels within that world. |
| `FILTERED` | Relays chat only if the sender is located in a world listed under `enabled-worlds`. | Checks `enabledWorlds.contains(world.getName())`, then verifies public audience. Messages from unlisted worlds (staff realms, builder worlds, minigames) are rejected. |

---

## 5. Modern Paper Chat & Sliding-Window Deduplication

- **Paper Adventure Chat (`PaperChatBridge`)**: On Paper servers, MineBridge dynamically binds to modern `io.papermc.paper.event.player.AsyncChatEvent` using reflection, evaluating audience viewers and extracting plain text from Adventure components. It maintains complete binary compatibility with Spigot servers (falling back to `AsyncPlayerChatEvent`).
- **Chat Deduplication (`ChatDeduplicator`)**: To prevent duplicate message dispatch across Paper's dual modern/legacy event pipelines or during rapid reload cycles, MineBridge tracks messages within a **sliding 2-second window** keyed by `(PlayerUUID, MessageContent)`. Duplicate transmissions are automatically suppressed.

---

## 6. Five Optional Plugin Compatibility Integrations

MineBridge carries **zero mandatory dependencies**. When popular third-party plugins are detected, modular runtime adapters are activated with deterministic precedence:

### 6.1 LuckPerms (Native Prefix & Suffix Support)
- **Features**: Resolves effective player prefixes (`{prefix}`) and suffixes (`{suffix}`) via LuckPerms' native API.
- **Context-Aware**: Evaluates per-world, per-server, and custom permissions contexts via `ContextManager.getQueryOptions(Player)`.
- **Formatting Sanitization**: Automatically strips section sign (`§`) and ampersand (`&`) color codes before Discord Markdown escaping, preventing raw formatting codes from appearing in Discord.
- **Clean Message Spacing**: Formatted with intelligent whitespace handling: if a prefix is present, a trailing space is added cleanly; if absent, no leading or extra whitespace is inserted.
- **Precedence**: When both LuckPerms and Vault are installed, LuckPerms takes precedence to prevent duplicate prefixes.

### 6.2 Vault (Chat & Permission Compatibility Fallback)
- **Features**: Compatibility layer for alternative permissions and chat managers (e.g. PermissionsEx, UltraPermissions, GroupManager).
- **Independent Provider Resolution**: Resolves `net.milkbowl.vault.chat.Chat` and `net.milkbowl.vault.permission.Permission` providers independently via Bukkit `ServicesManager`.
- **Graceful Fallback**: If LuckPerms is absent, Vault provides player prefixes and suffixes.

### 6.3 EssentialsX (Nickname Support)
- **Features**: Resolves player nicknames via `{nickname}` and `{display_name}`.
- **Formatting**: Automatically strips EssentialsX nickname prefix tildes (`~`) and color codes. Falls back to Bukkit display name and real username.
- **Identity Integrity**: `{player}` **always** returns the genuine Minecraft account username (`player.getName()`). Nicknames are never used as player identifiers for moderation or logging, preventing identity spoofing.
- **Privacy Protection**: EssentialsX private messaging (`/msg`, `/tell`, `/w`, `/r`), muted players, and commands are strictly kept out of Discord.

### 6.4 Multiverse-Core (Multi-World Chat & Scoping)
- **Features**: Resolves world identifiers (`{world}`) and custom world aliases (`{world_alias}`).
- **Fallback**: If Multiverse-Core is absent or an alias is unconfigured, `{world_alias}` falls back to the Bukkit world name (`world.getName()`).

### 6.5 PlaceholderAPI (Template Placeholders)
- **Features**: Expands arbitrary `%...%` placeholders in administrator-configured templates (`messages.minecraft-to-discord`, `discord.webhook.username`, `discord.webhook.avatar-url`).
- **Security & Injection Prevention**: PlaceholderAPI is **strictly** evaluated on trusted administrator templates *prior* to message insertion. Player chat messages (`{message}`) are **never** evaluated by PlaceholderAPI, preventing malicious players from executing placeholder injection attacks (e.g. `%vault_eco_balance%`, `%server_ram%`).
- **Fast-Path Performance**: Quickly skips processing when templates do not contain the `%` character.

---

## 7. Webhook Delivery Pipeline & Rate Limiting

In `WEBHOOK` mode, MineBridge operates a dedicated delivery pipeline:

- **Asynchronous Worker Thread**: Webhook dispatches run on a dedicated daemon thread (`MineBridge-WebhookWorker`) without impacting main-thread server ticks.
- **Bounded FIFO Queue**: Messages are buffered in a queue of 100 messages, protecting server memory during network latency or Discord API slowdowns.
- **Discord HTTP 429 Rate-Limit Backoff**: Automatically parses Discord's `Retry-After` HTTP header and JSON `retry_after` payload, pausing the worker until the cooldown expires and retrying up to 3 times before dropping.
- **Dropped Message Tracking**: Tracks rejected or overflowed messages via an atomic counter reported in `/mb status`.
- **Secret Masking**: Webhook URLs contain sensitive tokens. MineBridge automatically masks them in logs and status commands (`https://discord.com/api/webhooks/<id>/********`).

---

## 8. Modrinth Update Checker

- **Automated Verification**: Asynchronously queries the public Modrinth API (`api.modrinth.com`) once during startup for newer stable, listed MineBridge releases using semantic version comparison.
- **Console Diagnostics**: Logs checking progress, up-to-date status, release alerts with download links, or non-fatal failure diagnostics.
- **In-Game Administrator Alerts**: Online players with `minebridge.admin` receive in-game update notices upon startup or when joining later.
- **Ordinary Player Exclusion**: Players without administrative permissions never receive update notices.
- **No Periodic Polling**: Executes strictly once on startup; no background polling.

---

## 9. Event Announcements & Discord Embeds

MineBridge provides structured embeds for all supported server events across both `BOT` and `WEBHOOK` modes:

- **Player Connection Events**: Join, leave, and first-join embeds with player heads and online counts.
- **Categorized Death Messages**: Classifies deaths into 10 categories (player kill, mob kill, fall, lava, fire, drowning, void, explosion, environmental, other) with custom in-game broadcasts and Discord embeds (`#D32F2F`).
- **Advancement & Challenge Announcements**: Relays story advancements (`#2196F3`) and challenge completions (`#F9A825`).
- **Footer Customization**: Global embed footer text (`discord.embed.footer.text`) and icon URL (`discord.embed.footer.icon-url`) supporting the `{server}` placeholder.
- **Mention Protection**: Embeds disable parsed mentions to prevent unwanted user tagging.

---

## 10. Built-In Commands & Diagnostics

Accessible via `/minebridge` or the `/mb` shortcut:

- **/mb help**: Displays context-sensitive help based on permissions and enabled features.
- **/mb status**: Shows active integration mode (`BOT` vs `WEBHOOK`), connection health, queue metrics, dropped messages, uptime, and hook statuses.
- **/mb server**: Displays current online player count and capacity.
- **/mb players**: Displays a formatted list of connected players.
- **/mb reload**: Pre-validates and reloads `config.yml`, updating active integration services live without server restarts.

---

## Related Documentation

- [Configuration Guide](Configuration)
- [Commands & Permissions](Commands-and-Permissions)
- [Compatibility](Compatibility)
- [Troubleshooting](Troubleshooting)
