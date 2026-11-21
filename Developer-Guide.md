# Developer Guide

Welcome to the MineBridge Developer Guide! This guide provides architecture overviews, build instructions, and guidelines for contributing to MineBridge.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture & Subsystems](#architecture--subsystems)
   - [3.1 LifecycleManager](#31-lifecyclemanager)
   - [3.2 ChatMetadataService & Hook Architecture](#32-chatmetadataservice--hook-architecture)
   - [3.3 ChatClassifier & Privacy Filtering](#33-chatclassifier--privacy-filtering)
   - [3.4 ChatDeduplicator](#34-chatdeduplicator)
   - [3.5 PaperChatBridge](#35-paperchatbridge)
   - [3.6 WebhookService](#36-webhookservice)
   - [3.7 UpdateChecker](#37-updatechecker)
4. [Development Environment](#development-environment)
5. [Building and Testing](#building-and-testing)
6. [Code Guidelines](#code-guidelines)
7. [Useful Links](#useful-links)

---

## Project Overview

MineBridge is an open-source Minecraft server plugin that bridges in-game chat and server events with Discord. It is engineered with a decoupled lifecycle, non-blocking asynchronous event handling, and defensive soft-dependency hooks.

---

## Technology Stack

- **Java**: Java 21 (LTS)
- **Minecraft Server API**: Spigot API 1.20.6 / Paper 1.20.6
- **Discord Library**: JDA (Java Discord API) 5.6.1
- **HTTP Client**: OkHttp 4.12.0 (for Webhook delivery and Modrinth API checks)
- **JSON Processing**: Gson 2.10.1
- **Build System**: Gradle 8.8+ with Gradle Shadow Plugin
- **Testing**: JUnit 5, Mockito 5, Bukkit Mock frameworks

---

## Architecture & Subsystems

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
    end

    subgraph Discord
        DS -->|Gateway / REST| DC[Discord Channel]
        WS -->|HTTPS Webhook| DC
    end
```

### 3.1 LifecycleManager
`com.minebridge.lifecycle.LifecycleManager` manages the decoupled plugin lifecycle.
- **Startup**: Validates configuration candidates. If credentials are missing, enters `INVALID_CONFIGURATION` without disabling the plugin.
- **Reloading**: Handles dynamic in-place updates via `/mb reload`. Rebinds `ChatListener` and `DiscordEventNotifier` references without re-registering Bukkit event handlers.
- **Mode Transitions**: Orchestrates runtime transitions between `BOT` and `WEBHOOK` modes, shutting down existing gateway or worker threads before spinning up the target service.

### 3.2 ChatMetadataService & Hook Architecture
`com.minebridge.hook.ChatMetadataService` serves as a unified abstraction layer over 5 optional integrations:
- `LuckPermsHook`: Resolves context-aware prefixes and suffixes directly via the LuckPerms API.
- `VaultHook`: Resolves chat prefixes via Vault's `Chat` provider when LuckPerms is absent.
- `EssentialsHook`: Resolves player nicknames and sanitized display names.
- `MultiverseHook`: Resolves custom world aliases with fallback to Bukkit world names.
- `PlaceholderApiHook`: Safely evaluates arbitrary `%...%` placeholders on configuration templates.

All hooks follow safe-loading patterns: classes are loaded only if the target plugin is present, and exceptions are trapped cleanly via `HookUtil.checkFatal()`.

### 3.3 ChatClassifier & Privacy Filtering
`com.minebridge.classifier.ChatClassifier` enforces strict privacy boundaries:
- Rejects whisper commands (`/msg`, `/tell`, `/w`, `/r`).
- Filters out bracketed channel prefixes (e.g. `[Party]`, `[Staff]`, `[Local]`, `[Faction]`).
- Evaluates recipient audience against `chat.cross-world.mode` (`GLOBAL`, `PER_WORLD`, or `FILTERED`).

### 3.4 ChatDeduplicator
`com.minebridge.chat.ChatDeduplicator` provides sliding time-window deduplication (default: 2.0 seconds) keyed by player UUID and message content. This guarantees that duplicate events across dual Paper/Bukkit pipelines or concurrent reloads never result in duplicate Discord messages.

### 3.5 PaperChatBridge
`com.minebridge.listener.PaperChatBridge` detects modern Paper environments at runtime and registers reflectively for `io.papermc.paper.event.player.AsyncChatEvent`, converting Adventure components into plain text while preserving compatibility with Spigot.

### 3.6 WebhookService
`com.minebridge.discord.WebhookService` executes outbound Discord deliveries using an asynchronous single-worker thread pool and an internal 100-item queue. It automatically handles HTTP 429 rate-limiting responses with exponential backoff.

### 3.7 UpdateChecker
`com.minebridge.update.UpdateChecker` connects to Modrinth API v2 (`https://api.modrinth.com/v2/project/minebridge/version`) during startup on a background thread. It compares release versions and notifies online players with `minebridge.admin` permissions.

---

## Development Environment

### Prerequisites
- **JDK 21** or higher.
- **Git**.
- An IDE with Gradle support (e.g., IntelliJ IDEA, Eclipse, VS Code).

### Getting the Source Code

```bash
git clone https://github.com/aridrochatterjee/Minebridge.git
cd Minebridge
```

---

## Building and Testing

### Compile and Assemble JAR

On Linux / macOS:
```bash
./gradlew build
```

On Windows:
```bash
gradlew.bat build
```

The compiled plugin JAR is generated at:
```text
build/libs/MineBridge-1.3.1.jar
```

### Running Test Suites

MineBridge includes over 50 unit tests covering lifecycle management, chat classification, deduplication, hook fallbacks, webhook delivery, and update checking.

Run all unit tests with:
```bash
./gradlew test
```

Generate test coverage reports:
```bash
./gradlew check
```

---

## Code Guidelines

When submitting pull requests or modifying the codebase:
1. **Target Java 21**: Utilize modern Java features (records, pattern matching, switch expressions) where appropriate.
2. **Defensive Hook Design**: Never introduce hard dependencies on optional plugins. Trapped reflection and Bukkit `ServicesManager` lookups must degrade gracefully.
3. **Thread Safety**: Never perform network I/O or blocking operations on the Minecraft server primary thread.
4. **Security by Design**: Never parse untrusted player input through placeholder engines. Never expose credentials in status outputs or log messages.
5. **Test Coverage**: Write unit tests for new formatting logic, classifiers, or lifecycle transitions.

---

## Useful Links

- [GitHub Repository](https://github.com/aridrochatterjee/Minebridge)
- [GitHub Issues](https://github.com/aridrochatterjee/Minebridge/issues)
- [Modrinth Project](https://modrinth.com/plugin/minebridge)
- [PaperMC Documentation](https://docs.papermc.io/)
- [JDA Documentation](https://jda.wiki/)

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/aridrochatterjee/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
