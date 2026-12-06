# Welcome to the MineBridge Wiki

[![GitHub Repository](https://img.shields.io/badge/GitHub-arideep92%2FMinebridge-blue?logo=github)](https://github.com/arideep92/Minebridge)
[![Modrinth Download](https://img.shields.io/badge/Modrinth-MineBridge-00AF5C?logo=modrinth)](https://modrinth.com/plugin/minebridge)
[![Version](https://img.shields.io/badge/Version-1.4.3-brightgreen)](https://github.com/arideep92/Minebridge/releases)

Welcome to the official documentation for **MineBridge**, a high-performance, lightweight Minecraft–Discord integration plugin for Paper and Spigot servers.

MineBridge connects your Minecraft server and Discord community with three distinct integration modes: **BOT Mode**, **WEBHOOK Mode**, and **HYBRID Mode**.

---

## What is MineBridge?

MineBridge bridges in-game Minecraft chat and server events with Discord channels. Engineered with a decoupled lifecycle, non-blocking asynchronous event handling, and defensive soft-dependency hooks, MineBridge operates seamlessly on standalone servers or heavily modified networks.

### Key Highlights in v1.4.3

- **Three Integration Modes**:
  - **BOT Mode**: Bidirectional chat synchronization (Minecraft ↔ Discord) and outbound embed events using JDA 5.
  - **WEBHOOK Mode**: Lightweight one-way outbound delivery (Minecraft → Discord) via asynchronous HTTP webhooks without requiring a bot account or gateway connection.
  - **HYBRID Mode**: The best of both worlds. Outbound Minecraft chat is delivered via Webhooks with dynamic player skin heads and display names, while inbound Discord chat is received via the Discord Bot gateway.
- **Modular 4-File Configuration**: Clean separation across `config.yml` (core settings), `messages.yml` (templates), `events.yml` (event routing & embeds), and `advanced.yml` (bot presence, formatting & cross-world routing).
- **Automated Legacy Migration**: Upgrading from single-file setups creates an idempotent safety backup in `plugins/MineBridge/backups/` and maps all 108 settings into the modular structure with zero data loss.
- **Environment Variable Resolution**: Inline `${VAR_NAME}` and `${VAR_NAME:default}` syntax for sensitive bot tokens and webhook URLs. Values are held in memory only and never written back to disk or leaked in `/mb status`.
- **Configurable Discord Bot Presence & Activity (`bot-presence`)**: Customize Discord bot status (`online`, `idle`, `dnd`, `invisible`, `offline`) and activity (`playing`, `watching`, `listening`, `competing`, `streaming`, `none`) in `advanced.yml` with `%online%`, `%max%`, and `%server%` placeholders and 60-second automatic refreshes.
- **Event Notification Embeds**:
  - Classic card embeds for **JOIN**, **FIRST JOIN**, and **LEAVE** (`PLAYER JOINED`, `WELCOME TO THE SERVER`, `PLAYER LEFT`) with `Player` / `Status` fields, timestamps, and plain-text fallback when `player-events.embeds.enabled` is `false`.
  - Compact DiscordSRV-style embeds for **DEATH**, **ADVANCEMENT**, **CHALLENGE**, **SERVER START**, and **SERVER STOP** without distracting default timestamps or footers.
- **Bidirectional Markdown Translation**: Translates Minecraft color and style codes (`&`, `§`, hex) into Discord Markdown (`**bold**`, `*italic*`, `__underline__`, `~~strike~~`, `||spoiler||`), and translates Discord Markdown into Minecraft chat codes. Raw `§` characters from Discord users are stripped to prevent color injection or rank spoofing.
- **Cracked & Online Skin Avatar Resolution (`SkinAvatarService`)**: Non-blocking player skin head resolution with bounded TTL caching (60m TTL, max 2000 entries), using name-based avatars (`https://mc-heads.net/avatar/{player}/100`) by default so offline/cracked accounts work out of the box alongside custom `{uuid}` / `{player}` templates.
- **Long Message Splitting (`WebhookMessageSplitter`)**: Automatically splits messages exceeding 2000 characters along natural line and word boundaries while preserving formatting across segments and protecting UTF-16 surrogate pairs (emojis).
- **Strict Privacy & Global Chat Enforcement**: `ChatClassifier` filters out private messages (`/msg`, `/tell`), staff channels, party chat, and non-global messages.
- **Five Optional Soft-Dependencies**: Native integration adapters for **LuckPerms**, **Vault**, **EssentialsX**, **Multiverse-Core**, and **PlaceholderAPI (PAPI)**.
- **Live Recovery via `/mb reload`**: Live configuration candidate validation and service transitions without restarting the server.
- **Modrinth Update Checker**: Non-blocking release checker that notifies online administrators (`minebridge.admin`) on startup and on join.

---

## Documentation Index

| Guide | Description |
|---|---|
| [Introduction](Introduction) | Architectural overview, design philosophy, and core principles. |
| [Installation](Installation) | Step-by-step setup guide for BOT, WEBHOOK, and HYBRID modes. |
| [Requirements](Requirements) | Server software, Java runtime, Discord credentials, and network requirements. |
| [Configuration](Configuration) | Complete reference for `config.yml`, `messages.yml`, `events.yml`, and `advanced.yml`. |
| [Features](Features) | In-depth breakdown of chat modes, embeds, Markdown translation, and integrations. |
| [Commands & Permissions](Commands-and-Permissions) | Command syntax, subcommands, permissions, and `/mb status` diagnostics. |
| [Compatibility](Compatibility) | Platform matrix, verified server software, and soft-dependency hooks. |
| [Troubleshooting](Troubleshooting) | Solutions for connection failures, rate limits, avatar resolution, and formatting issues. |
| [Frequently Asked Questions](FAQ) | Common questions, security practices, and troubleshooting tips. |
| [Developer Guide](Developer-Guide) | Subsystem architecture, JDA/OkHttp pipeline, and contribution standards. |
| [Building from Source](Building-from-Source) | Instructions for compiling the plugin using Gradle. |
| [Contributing](Contributing) | Guidelines for reporting issues and opening pull requests. |

---

## Quick Start

1. Download `MineBridge-1.4.3.jar` from [Modrinth](https://modrinth.com/plugin/minebridge) or [GitHub Releases](https://github.com/arideep92/Minebridge/releases).
2. Place the JAR in your server's `plugins/` directory and start the server.
3. Open `plugins/MineBridge/config.yml` and choose your mode (`BOT`, `WEBHOOK`, or `HYBRID`).
4. Enter your credentials (or set environment variables like `MINEBRIDGE_BOT_TOKEN`).
5. Run `/minebridge reload` (or `/mb reload`) in-game or via console to start the integration immediately.

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
