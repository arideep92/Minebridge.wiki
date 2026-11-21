# MineBridge Compatibility

MineBridge is designed for **Minecraft Java Edition** servers running Bukkit-compatible server software.

This page documents supported server platforms, Java requirements, API compatibility, and testing information for **MineBridge v1.3.1**.

---

## 1. Supported Server Platforms

| Server Platform | Compatibility | Status |
|---|---|---|
| **Paper** | Supported & Verified | Verified on Paper 1.20.6 with modern Adventure `AsyncChatEvent` support |
| **Purpur** | Supported | Verified |
| **Spigot** | API-compatible target (`1.20.6-R0.1-SNAPSHOT` / `api-version: '1.20'`) | Not independently verified on every release |

### Platform Distinction

- **Tested Platforms (Paper / Purpur)**: MineBridge is actively tested, built, and verified against Paper 1.20.6. On Paper servers, MineBridge dynamically activates `PaperChatBridge` to bind to Paper's modern asynchronous chat event (`io.papermc.paper.event.player.AsyncChatEvent`) with Adventure plain-text extraction and viewer audience inspection.
- **API-Compatible Targets (Spigot)**: MineBridge targets the Spigot API `1.20.6-R0.1-SNAPSHOT` with `api-version: '1.20'`. On non-Paper Bukkit/Spigot servers, MineBridge uses standard `AsyncPlayerChatEvent`.

---

## 2. Java and System Requirements

| Component | Requirement |
|---|---|
| Java Runtime | **Java 21 or newer** |
| Minecraft Edition | Minecraft: Java Edition |
| Plugin API Version | Spigot API `1.20.6-R0.1-SNAPSHOT` (`api-version: '1.20'`) |
| Plugin Version | **1.3.1** |

Make sure your server environment runs Java 21 or newer before installing MineBridge.

---

## 3. Integration Mode Compatibility

MineBridge 1.3.1 provides two distinct integration architectures:

### BOT Mode Compatibility
- Requires a Discord bot application created via the [Discord Developer Portal](https://discord.com/developers/applications).
- Requires a valid bot token (via `discord.bot-token` or `MINEBRIDGE_BOT_TOKEN`).
- Requires **Message Content Intent** enabled under your application's Bot settings in Discord Developer Portal.
- Requires a valid 17–20 digit Discord Snowflake text channel ID (`discord.channel-id`).
- Requires bot channel permissions: `View Channels`, `Send Messages`, `Embed Links`, and `Read Message History`.
- Backward compatible with existing BOT configurations from prior releases.

### WEBHOOK Mode Compatibility
- Requires a Discord webhook URL (`https://discord.com/api/webhooks/...` or `discordapp.com`).
- Does **not** require a Discord bot account, bot token, or gateway connection.
- Does **not** require privileged gateway intents.
- Webhook mode is strictly outbound (Minecraft → Discord); it cannot receive Discord chat into Minecraft.

---

## 4. Optional Plugin Compatibility (Soft Dependencies)

MineBridge is a **100% standalone plugin** with zero mandatory dependencies. When popular plugins are present, MineBridge activates modular reflection adapters:

| Plugin | Compatible Versions | Supported Placeholders | Notes |
|---|---|---|---|
| **LuckPerms** | 5.x | `{prefix}`, `{suffix}` | Context-aware prefix and suffix lookups via `ContextManager.getQueryOptions(Player)`. Strips color codes and formatting. Precedes Vault. |
| **Vault** | 1.7+ | `{prefix}`, `{suffix}` | Fallback for alternative permission/chat plugins. Independent resolution of `Chat` and `Permission` services via Bukkit `ServicesManager`. |
| **EssentialsX** | 2.x | `{nickname}`, `{display_name}` | Nickname resolution with tilde/color stripping. `{player}` is strictly preserved as the genuine account name. Whispers/mutes excluded from Discord. |
| **Multiverse-Core** | 4.x | `{world}`, `{world_alias}` | World alias resolution with fallback to Bukkit world name. Used by `chat.cross-world.mode`. |
| **PlaceholderAPI** | 2.x | `%...%` | Expands placeholders on trusted administrator templates only. Player chat messages are never evaluated, preventing injection attacks. |

> [!NOTE]
> All optional hooks use isolated error handling (`HookUtil`). If any third-party plugin fails, throws an exception, or is uninstalled, MineBridge catches the error and falls back safely without disabling itself or crashing the server.

---

## 5. Tested Subsystems Matrix

The following components and subsystems have been verified in the MineBridge 1.3.1 test suite:

| Component / Subsystem | Test Result | Verification Scope |
|---|---|---|
| Paper 1.20.6 Runtime | Tested | Verified on Java 21 |
| Purpur Runtime | Tested | Verified |
| BOT Mode Integration | Tested | Bidirectional chat and embeds via JDA 5.6.1 |
| WEBHOOK Mode Integration | Tested | Outbound delivery via asynchronous OkHttp |
| Rate-Limiting & 429 Backoff | Tested | Exponential backoff and `Retry-After` parsing |
| LuckPerms Prefix & Suffix | Tested | Native context-aware cached lookup and fallback |
| Vault Hook | Tested | Independent Chat and Permission provider fallback |
| EssentialsX Nicknames | Tested | Nickname resolution and account name protection |
| Multiverse-Core Hook | Tested | World alias resolution and fallback |
| PlaceholderAPI Hook | Tested | Template evaluation and message injection prevention |
| Cross-World Chat Scoping | Tested | `GLOBAL`, `PER_WORLD`, and `FILTERED` modes |
| Strict Chat Classifier | Tested | Multi-stage recipient verification and privacy filtering |
| Chat Deduplicator | Tested | Sliding-window duplicate suppression |
| Paper Modern Chat Bridge | Tested | Dynamic binding to Paper `AsyncChatEvent` |
| In-Place Configuration Reload | Tested | `/mb reload` service transition and recovery |
| First-Time Startup Handling | Tested | Default config creation and non-disabling startup |

---

## 6. Reporting Compatibility Issues

If you encounter compatibility issues, please report them on [GitHub Issues](https://github.com/aridrochatterjee/Minebridge/issues) and include:

1. Minecraft server version and build number.
2. Server software (Paper, Purpur, or Spigot).
3. Java version (`java -version`).
4. MineBridge version (1.3.1).
5. Active integration mode (`BOT` or `WEBHOOK`).
6. Installed plugins (`/plugins`).
7. Relevant console logs or stack traces (ensure bot tokens and webhook URLs are masked).

---

## Related Documentation

- [Requirements](Requirements)
- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Features](Features)
- [Commands & Permissions](Commands-and-Permissions)
