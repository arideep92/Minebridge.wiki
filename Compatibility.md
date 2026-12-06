# Compatibility

This document outlines the software compatibility, platform support, and third-party plugin integrations for MineBridge v1.4.3.

---

## Table of Contents

1. [Minecraft Server Platform Matrix](#minecraft-server-platform-matrix)
2. [Java Runtime Compatibility](#java-runtime-compatibility)
3. [Discord API & Library Compatibility](#discord-api--library-compatibility)
4. [Optional Plugin Integrations](#optional-plugin-integrations)
   - [Deterministic Hook Precedence](#deterministic-hook-precedence)
5. [Automated Test Suite Matrix](#automated-test-suite-matrix)
6. [Next Steps](#next-steps)

---

## Minecraft Server Platform Matrix

MineBridge is compiled against **Spigot API 1.20.6-R0.1-SNAPSHOT** and is fully verified against Paper 1.20.6 and Purpur 1.20.6.

| Platform | Version | Status | Architectural Notes |
|---|---|---|---|
| **Paper** | `1.20.6` | **Tested & Recommended** | Uses `PaperChatBridge` to bind dynamically to `io.papermc.paper.event.player.AsyncChatEvent` with Adventure plain-text extraction off-thread and main-thread Bukkit dispatch. |
| **Purpur** | `1.20.6` | **Tested & Supported** | Fork of Paper; completely binary-compatible. |
| **Spigot** | `1.20.6` | **Supported (API Target)** | Uses standard `org.bukkit.event.player.AsyncPlayerChatEvent`. |
| **CraftBukkit** | Legacy | Untested | Requires modern Spigot API methods. |
| **Forks (Folia, etc.)** | `1.20.6` | Experimental | MineBridge uses asynchronous threads for Discord I/O and standard Bukkit schedulers. |

> [!NOTE]
> MineBridge detects Paper at runtime via reflection. If Paper classes are present, it automatically uses Paper's modern Adventure chat pipeline. On standard Spigot servers, it falls back cleanly to Bukkit's chat events without throwing `ClassNotFoundException`.

---

## Java Runtime Compatibility

MineBridge requires **Java 21 (LTS)** or newer.

| Java Version | Compatibility Status | Notes |
|---|---|---|
| **Java 21 (LTS)** | **Primary Target** | Compiled with `--release 21`. Recommended for production servers. |
| **Java 22+** | **Compatible** | Forward-compatible with newer standard Java releases. |
| **Java 17 or older** | **Incompatible** | Will fail to load on startup with `UnsupportedClassVersionError` (class file version 65.0). |

---

## Discord API & Library Compatibility

MineBridge bundles fully shaded and relocated dependencies under `com.minebridge.libs.*` to prevent classpath collisions with other plugins:

| Library | Bundled Version | Purpose | Relocated Package |
|---|---|---|---|
| **JDA (Java Discord API)** | `5.6.1` | Discord Gateway connection, inbound chat, and bot embeds | `com.minebridge.libs.jda` |
| **OkHttp** | `4.12.0` | Asynchronous HTTP webhook deliveries and Modrinth API calls | `com.minebridge.libs.okhttp3` |
| **Okio** | `3.6.0` | High-performance I/O for OkHttp | `com.minebridge.libs.okio` |
| **Jackson Databind** | `2.15.2` | High-speed JSON serialization for JDA and Discord payloads | `com.minebridge.libs.jackson` |
| **SLF4J API** | Bundled (JDA) | Internal JDA logging without colliding with server SLF4J | `com.minebridge.libs.slf4j` |

---

## Optional Plugin Integrations

All five integrations are declared as soft-dependencies (`softdepend` in `plugin.yml`). MineBridge uses safe reflection adapters via `HookUtil`:

| Plugin | Supported Versions | Key Functionality | Fallback Behavior When Absent |
|---|---|---|---|
| **LuckPerms** | `5.x+` | Context-aware group prefixes (`{prefix}`) and suffixes (`{suffix}`). | Falls back to Vault Chat or empty strings `""`. |
| **Vault** | `1.7+` | Fallback chat prefix/suffix resolution via `net.milkbowl.vault.chat.Chat`. | Resolves prefix/suffix to empty strings `""`. |
| **EssentialsX** | `2.20+` | Nickname resolution (`{nickname}`, `{display_name}`). Suppresses whispers (`/msg`). | Falls back to Bukkit display name and real account name. |
| **Multiverse-Core** | `4.x+` | Custom world aliases (`{world_alias}`). | Falls back to Bukkit world name (`{world}`). |
| **PlaceholderAPI** | `2.11+` | Arbitrary `%...%` placeholders in administrator configuration templates. | Leaves `%...%` tokens unparsed or skips fast-path if `%` is absent. |

### Deterministic Hook Precedence
When multiple plugins are installed:
1. **Prefix / Suffix**: `LuckPerms` > `Vault` > None (avoids duplicate prefixes).
2. **Nicknames**: `EssentialsX` > `Player.getDisplayName()` > `Player.getName()`.
3. **World Identity**: `Multiverse-Core` (`{world_alias}`) > `World.getName()` (`{world}`).

---

## Automated Test Suite Matrix

MineBridge v1.4.3 is validated through automated JUnit 5 test suites (`538` tests passing) covering all architectural layers:

| Test Suite | Coverage Area |
|---|---|
| `LifecycleManagerTest` | Decoupled startup, live recovery from `INVALID_CONFIGURATION`, all 9 reload mode transitions (`BOT`, `WEBHOOK`, `HYBRID`). |
| `ConfigManagerTest` | Modular candidate loading, validation rules, environment variable expansion `${VAR}`, and backup creation. |
| `MinecraftToDiscordFormatterTest` | Translation of `&`/`§` codes (bold, italic, underline, strike, obfuscated) into Discord Markdown. |
| `DiscordToMinecraftFormatterTest` | Translation of Discord Markdown into Minecraft `§` codes, stripping raw `§` characters, URL normalization. |
| `SkinAvatarServiceTest` | Bounded TTL caching (`CacheKey`), name & UUID avatar resolution, fallback to Steve avatar. |
| `WebhookMessageSplitterTest` | 2000-character message chunking, style preservation across segments, UTF-16 surrogate pair protection. |
| `ChatClassifierTest` | Strict global-chat enforcement, command exclusion, whisper suppression, NPC filtering, and audience verification. |
| `ChatDeduplicatorTest` | Sliding 2-second time window cache preventing duplicate relays across dual pipelines. |
| `DiscordEmbedFactoryTest` | Restored join/leave card embeds (`Player`/`Status` + footer/timestamp) & compact death/advancement/server embeds. |
| `DiscordServicePresenceTest` | Bot status, activity types, `%online%`/`%max%`/`%server%` expansion, blank-text safety. |
| `WebhookServiceTest` | Asynchronous OkHttp delivery, HTTP 429 exponential backoff, bounded queue metrics. |
| `UpdateCheckerTest` | Semantic version parsing, Modrinth API v2 integration, non-blocking notification delivery. |

---

## Next Steps

- Consult the [Installation Guide](Installation) to configure your server.
- Review [Commands & Permissions](Commands-and-Permissions) for available commands.
- View [Troubleshooting](Troubleshooting) if you experience issues.

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
