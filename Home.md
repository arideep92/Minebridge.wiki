# MineBridge

### Minecraft × Discord Integration (v1.3.1)

Welcome to the official MineBridge documentation wiki. MineBridge is a lightweight, reliable, high-performance Minecraft-to-Discord integration plugin for Spigot and Paper servers. It seamlessly bridges in-game Minecraft chat and server events with your Discord community.

---

## ✨ Key Features in v1.3.1

- **Dual Integration Modes**:
  - **BOT Mode (Default)**: JDA-based bidirectional chat relay (Minecraft ↔ Discord) and rich Discord event embeds.
  - **WEBHOOK Mode**: Lightweight, outbound-only delivery (Minecraft → Discord) via asynchronous HTTP webhooks without requiring a Discord bot application or gateway connection.
- **Resilient Startup & Live Recovery**:
  - Automatically creates a default `config.yml` on first startup if missing.
  - Never disables the plugin on empty or unconfigured Discord tokens; Minecraft-side features and commands remain fully active while reporting `INVALID_CONFIGURATION`.
  - Live recovery via `/minebridge reload` (`/mb reload`) connects Discord without restarting the server.
- **Strict Global Chat Synchronization & Privacy Protection**:
  - Synchronizes only genuine public global chat.
  - Automatically filters private whispers (`/msg`, `/tell`, `/w`), faction, team, party, guild, staff, and local/proximity channels.
  - Evaluates message recipients to fail closed on any private channel leaks.
  - Natively binds to modern Paper `AsyncChatEvent` with sliding-window deduplication (`ChatDeduplicator`).
- **Cross-World Chat Scoping**:
  - Configure chat delivery scope across multi-world servers: `GLOBAL`, `PER_WORLD`, or `FILTERED` (whitelist).
- **Five Optional Plugin Integrations**:
  - **LuckPerms**: Context-aware player prefixes (`{prefix}`) and suffixes (`{suffix}`) with automatic formatting code stripping and non-blocking cached lookups.
  - **Vault**: Compatibility fallback for alternative permission and chat plugins; resolves prefixes/suffixes when LuckPerms is absent.
  - **EssentialsX**: Resolves player nicknames (`{nickname}`, `{display_name}`) while preserving identity integrity (`{player}` strictly returns the real account username).
  - **Multiverse-Core**: Multi-world name resolution (`{world}`) and custom world aliases (`{world_alias}`).
  - **PlaceholderAPI**: Safe expansion of arbitrary `%...%` placeholders evaluated strictly on trusted administrator templates (player chat messages are never evaluated, preventing placeholder injection).
- **Modrinth Update Checker**:
  - Automatically checks for newer stable MineBridge releases on Modrinth during startup and alerts console and administrators (`minebridge.admin`).
- **Rich Event Embeds**:
  - Configurable Discord embeds for player joins/leaves, first-time joins, categorized deaths, and advancements/challenges with custom embed footers (`{server}`).

---

## 📚 Documentation Index

| Section | Description |
|---|---|
| [Introduction](Introduction) | Overview of MineBridge's architecture and design goals |
| [Requirements](Requirements) | Java, server platform, Discord, and network prerequisites |
| [Installation](Installation) | Step-by-step installation, first-time setup, and live recovery |
| [Configuration](Configuration) | Complete configuration reference, cross-world chat, placeholders, and examples |
| [Features](Features) | Comprehensive breakdown of all v1.3.1 systems and integrations |
| [Commands & Permissions](Commands-and-Permissions) | Subcommands (`/mb`), mode-aware status reporting, and permission nodes |
| [Compatibility](Compatibility) | Tested platforms, API targets, Paper Adventure support, and soft dependencies |
| [Troubleshooting](Troubleshooting) | Common issues, connection states, privacy filters, and diagnostic steps |
| [FAQ](FAQ) | Frequently asked questions regarding setup, performance, and security |
| [Developer Guide](Developer-Guide) | Code architecture, build instructions, and testing guidelines |
| [Building from Source](Building-from-Source) | Compiling the plugin from source using the Gradle wrapper |
| [Contributing](Contributing) | Guidelines for contributing code, tests, and documentation |

---

## 🔗 Project Links

- [GitHub Repository](https://github.com/aridrochatterjee/Minebridge)
- [GitHub Issues](https://github.com/aridrochatterjee/Minebridge/issues)
- [Modrinth Project Page](https://modrinth.com/plugin/minebridge)

---

*MineBridge — Connecting Minecraft communities with Discord.*
