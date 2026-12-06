# Developer Guide

Welcome to the MineBridge Developer Guide! This document details the software architecture, subsystem pipelines, build configuration, and development standards for MineBridge v1.4.3.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture & Subsystem Pipelines](#architecture--subsystem-pipelines)
   - [3.1 LifecycleManager & Transition State Machine](#31-lifecyclemanager--transition-state-machine)
   - [3.2 Modular Configuration & Migration Engine](#32-modular-configuration--migration-engine)
   - [3.3 Bidirectional Chat & Markdown Formatting Engine](#33-bidirectional-chat--markdown-formatting-engine)
   - [3.4 Skin Avatar Resolution Service (SkinAvatarService)](#34-skin-avatar-resolution-service-skinavatarservice)
   - [3.5 Long Webhook Message Splitting (WebhookMessageSplitter)](#35-long-webhook-message-splitting-webhookmessagesplitter)
   - [3.6 Event Embed Architecture (DiscordEmbedFactory)](#36-event-embed-architecture-discordembedfactory)
   - [3.7 ChatClassifier & Privacy Filtering](#37-chatclassifier--privacy-filtering)
   - [3.8 ChatDeduplicator](#38-chatdeduplicator)
   - [3.9 ChatMetadataService & Hook Architecture](#39-chatmetadataservice--hook-architecture)
   - [3.10 WebhookService & Rate-Limiting](#310-webhookservice--rate-limiting)
   - [3.11 UpdateChecker](#311-updatechecker)
4. [Development Environment Setup](#development-environment-setup)
5. [Building and Testing](#building-and-testing)
6. [Code Guidelines & Standards](#code-guidelines--standards)
7. [Useful Links](#useful-links)

---

## Project Overview

MineBridge is an open-source Minecraft server plugin providing three supported integration modes (**BOT**, **WEBHOOK**, and **HYBRID**). It is engineered with a decoupled lifecycle, non-blocking asynchronous event handling, defensive soft-dependency reflection, and strict global-chat-only privacy guarantees.

---

## Technology Stack

- **Java**: Java 21 (LTS) — utilizing modern Java records, pattern matching, and switch expressions.
- **Minecraft Server API**: Spigot API 1.20.6 / Paper 1.20.6 (`EventPriority.MONITOR`).
- **Discord Gateway & API**: JDA (Java Discord API) 5.6.1 (shaded & relocated under `com.minebridge.libs.jda`, with SLF4J relocated under `com.minebridge.libs.slf4j`).
- **HTTP Client**: OkHttp 4.12.0 (shaded & relocated under `com.minebridge.libs.okhttp3`).
- **Build System**: Gradle 8.14.6 wrapper with `com.gradleup.shadow` 8.3.6.
- **Testing**: JUnit 5 (JUnit Jupiter 6.1.3 engine), Mockito 5.

---

## Architecture & Subsystem Pipelines

```mermaid
flowchart TD
    subgraph Minecraft Server
        PC[Paper AsyncChatEvent] --> PCB[PaperChatBridge]
        BC[Bukkit AsyncPlayerChatEvent] --> CL[ChatListener]
        PCB --> CL
        CL --> CC[ChatClassifier]
        CC -->|Pass| CD[ChatDeduplicator]
        CC -->|Drop| Drop[Discard Private / Non-Global]
        CD -->|Unique| CMS[ChatMetadataService]
        CMS -->|Resolve Prefixes / Nicknames| LM[LifecycleManager]
    end

    subgraph Dispatch Pipeline
        LM -->|BOT Mode| DS[DiscordService / JDA]
        LM -->|WEBHOOK Mode| WS[WebhookService / OkHttp]
        LM -->|HYBRID Mode| HY[Directional Router]
        HY -->|Outbound Chat & Events| WS
        HY -->|Inbound Chat| DS
    end

    subgraph Discord
        DS -->|Gateway / REST| DC[Discord Channel]
        WS -->|HTTPS Webhook| DC
        DC -->|User Chat| DS
    end
```

### 3.1 LifecycleManager & Transition State Machine
`com.minebridge.lifecycle.LifecycleManager` manages the decoupled plugin lifecycle:
- **Startup**: Validates candidate settings. If credentials are missing, enters `INVALID_CONFIGURATION` without disabling the plugin or canceling Bukkit listeners.
- **Live In-Place Reloading**: `/mb reload` validates candidates in memory before committing. Re-binds `ChatListener` and `DiscordEventNotifier` references dynamically without re-registering Bukkit listeners.
- **Full 9-Mode Transition State Machine**: Safely transitions across all 9 combinations (`BOT <-> HYBRID`, `WEBHOOK <-> HYBRID`, `BOT <-> WEBHOOK`, and same-mode reloads), shutting down prior gateways and worker threads before activating target services.

### 3.2 Modular Configuration & Migration Engine
- **Modular Loaders**: Loads `config.yml`, `messages.yml`, `events.yml`, and `advanced.yml` through `ConfigLoader` and `ConfigDefaults`.
- **Environment Variable Engine**: Resolves `${VAR_NAME}` and `${VAR_NAME:default}` on sensitive strings and channel IDs.
- **ConfigMigrationManager**: Detects legacy single-file setups, generates safety backups in `plugins/MineBridge/backups/`, maps 108 keys to the 4 files, and sets `migration.version: 1`.

### 3.3 Bidirectional Chat & Markdown Formatting Engine
- **`MinecraftToDiscordFormatter`**: Translates `&`/`§` codes (including hex `§x`, `&#`, `{#}`) into Discord Markdown (`**bold**`, `*italic*`, `__underline__`, `~~strike~~`, `||spoiler||`). Normalizes colors and escapes user-supplied Markdown.
- **`DiscordToMinecraftFormatter`**: Translates Discord Markdown into Minecraft `§` codes (`§l`, `§o`, `§n`, `§m`, `§7`). Strips raw `§` characters to prevent unauthorized color injection or rank spoofing.

### 3.4 Skin Avatar Resolution Service (`SkinAvatarService`)
- Resolves player skin head avatars by player name (`https://mc-heads.net/avatar/{player}/100` by default for online and cracked/offline compatibility) or `{uuid}` templates (`https://crafatar.com/avatars/{uuid}?overlay`).
- Thread-safe, non-blocking `ConcurrentHashMap` TTL cache keyed by `CacheKey(uuid, playerName, template, serverName)` (default TTL: 60 minutes, max 2000 entries).
- Automatically clears entries on player quit and service shutdown, falling back safely to the configured server webhook avatar (`""` for unresolved templates) if lookup fails.

### 3.5 Long Webhook Message Splitting (`WebhookMessageSplitter`)
- Splits outbound messages exceeding 2000 characters into valid segments (`<= 2000` chars).
- Detects natural newline and word boundaries.
- Preserves UTF-16 surrogate pairs (emojis) and propagates open styling tags across segment boundaries.

### 3.6 Event Embed Architecture (`DiscordEmbedFactory`)
- Builds classic card embeds (`Player` / `Status` fields, timestamps, `DEFAULT_FOOTER = "MineBridge | Minecraft Events"`) for `PLAYER JOINED`, `WELCOME TO THE SERVER`, and `PLAYER LEFT`, alongside compact DiscordSRV-style embeds for deaths, advancements, challenges, and server online/offline events.
- Event-specific colors: Join (`#43B581`), First Join (`#FAA61A`), Leave (`#EF5350`), Death (`#E74C3C`), Advancement (`#3498DB`), Challenge (`#F1C40F`), Server Online (`#43B581`), Server Offline (`#EF5350`).

### 3.7 ChatClassifier & Privacy Filtering
`com.minebridge.listener.ChatClassifier` enforces strict privacy boundaries:
- Discards whisper commands (`/msg`, `/tell`, `/w`, `/r`).
- Rejects tagged channel prefixes (`[Party]`, `[Staff]`, `[Local]`, `[Faction]`, etc.).
- Verifies audience viewers against `chat-routing.cross-world.mode` (`GLOBAL`, `PER_WORLD`, `FILTERED`); both Bukkit `AsyncPlayerChatEvent` and Paper `AsyncChatEvent` (`PaperChatBridge`) are marshaled onto the Bukkit main thread via `ChatListener.dispatchOnMainThread(...)` before accessing server/plugin APIs.

### 3.8 ChatDeduplicator
`com.minebridge.listener.ChatDeduplicator` maintains a thread-safe sliding 2.0-second time-window cache keyed by `(PlayerUUID, MessageContent)`, preventing duplicate relays across Paper's dual pipelines.

### 3.9 ChatMetadataService & Hook Architecture
`com.minebridge.hook.ChatMetadataService` unifies all five optional integrations:
- `LuckPermsHook`: Resolves context-aware prefixes and suffixes.
- `VaultHook`: Resolves chat prefixes via Vault Chat when LuckPerms is absent.
- `EssentialsHook`: Resolves player nicknames while keeping `{player}` pinned to `player.getName()`.
- `MultiverseHook`: Resolves world aliases with fallback to Bukkit world names.
- `PlaceholderApiHook`: Safely evaluates `%...%` placeholders on configuration templates only.

### 3.10 WebhookService & Rate-Limiting
Executes outbound deliveries using a dedicated background worker thread pool and an internal 100-item queue with exponential backoff for HTTP 429 responses.

### 3.11 UpdateChecker
Asynchronously queries Modrinth API v2 on startup, comparing semantic versions and alerting online administrators with `minebridge.admin` permission.

---

## Development Environment Setup

### Prerequisites
- **JDK 21** or higher.
- **Git**.
- An IDE with Gradle support (IntelliJ IDEA recommended).

### Cloning the Repository

```bash
git clone https://github.com/arideep92/Minebridge.git
cd MineBridge
```

---

## Building and Testing

### Compile and Package Shadow JAR

On Linux / macOS:
```bash
./gradlew shadowJar
```

On Windows:
```cmd
gradlew.bat shadowJar
```

The compiled shaded JAR is output to:
```text
build/libs/MineBridge-1.4.3.jar
```

### Running Test Suites

Run all automated unit test suites with:
```bash
./gradlew test
```

Generate test coverage reports:
```bash
./gradlew check
```

---

## Code Guidelines & Standards

1. **Target Java 21**: Utilize modern Java features (records, pattern matching, switch expressions) where appropriate.
2. **Defensive Hook Design**: Never introduce hard compile dependencies on optional plugins. Trapped reflection via `HookUtil` must degrade cleanly.
3. **Thread Safety**: Never perform network I/O, webhook transmissions, or blocking operations on the Minecraft primary server thread.
4. **Security by Design**: Never parse untrusted player input through placeholder engines. Never expose secrets or bot tokens in status outputs or log messages.
5. **Test Coverage**: Add corresponding JUnit test cases when introducing new formatters, classifiers, or lifecycle transitions.

---

## Useful Links

- [GitHub Repository](https://github.com/arideep92/Minebridge)
- [GitHub Issues](https://github.com/arideep92/Minebridge/issues)
- [Modrinth Project](https://modrinth.com/plugin/minebridge)
- [PaperMC Documentation](https://docs.papermc.io/)
- [JDA Documentation](https://jda.wiki/)

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
