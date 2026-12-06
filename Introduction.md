# Introduction

MineBridge is an enterprise-grade Minecraft-to-Discord bridge plugin designed for modern Paper, Purpur, and Spigot servers running **Java 21**.

It synchronizes in-game chat, player connections, deaths, advancement completions, and server lifecycle events with Discord text channels while enforcing strict privacy boundaries.

---

## Table of Contents

1. [Design Philosophy](#design-philosophy)
2. [Three Integration Modes](#three-integration-modes)
3. [Architecture Overview](#architecture-overview)
4. [Modular Configuration Architecture](#modular-configuration-architecture)
5. [Strict Privacy & Identity Protection](#strict-privacy--identity-protection)
6. [Defensive Soft-Dependency Architecture](#defensive-soft-dependency-architecture)
7. [Next Steps](#next-steps)

---

## Design Philosophy

MineBridge is built upon five foundational architectural principles:

1. **Non-Blocking Asynchronous Concurrency**:
   Network I/O, Discord gateway handshakes, HTTP webhook transmissions, and skin avatar lookups never execute on the Minecraft main server thread. Chat messages and server tick loops remain entirely decoupled.

2. **Decoupled Startup & Resilient Lifecycle**:
   If credentials are missing or invalid on initial startup, MineBridge **never** unloads itself or crashes the server. In-game commands (`/mb`), listeners, and metadata hooks remain fully operational in the non-fatal `INVALID_CONFIGURATION` state, allowing administrators to configure the plugin and recover live via `/mb reload`.

3. **Directional Transport Independence**:
   Outbound delivery and inbound reception operate as isolated components. In HYBRID mode, outbound webhook delivery continues uninterrupted if the Discord bot gateway reconnects; inbound chat relay continues uninterrupted if webhooks encounter rate limits.

4. **Strict Global Privacy by Default**:
   MineBridge guarantees that private whispers (`/msg`, `/tell`), staff channels, party chats, and local proximity conversations never leak to Discord. The `ChatClassifier` engine inspects audience viewer lists and fails closed whenever classification is ambiguous.

5. **Defensive Soft-Dependency Isolation**:
   Integrations with LuckPerms, Vault, EssentialsX, Multiverse-Core, and PlaceholderAPI are completely optional. All hooks use safe reflection adapters that degrade gracefully if target plugins are absent or throw exceptions.

---

## Three Integration Modes

MineBridge v1.4.3 supports three distinct integration modes configured via `discord.mode` in `config.yml`:

```
                  Which Integration Mode Do You Need?
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         ▼                         ▼                         ▼
     BOT Mode                WEBHOOK Mode               HYBRID Mode
 • Bidirectional chat      • Outbound only (MC → Disc) • Best of both worlds
 • JDA Gateway connection  • Fast HTTP delivery        • Webhook outbound chat
 • Channel text embeds     • No bot account needed     • Bot inbound chat
 • Needs Bot Token & ID    • Just a Webhook URL        • Player skin head avatars
 • Needs Message Content   • Lightweight worker        • Single event path
```

| Feature / Capability | BOT Mode | WEBHOOK Mode | HYBRID Mode |
|---|---|---|---|
| **Minecraft → Discord Chat** | Bot gateway relay | Webhook delivery | **Webhook delivery** (dynamic player avatars) |
| **Discord → Minecraft Chat** | Bot gateway listener | Unsupported (one-way) | **Bot gateway listener** |
| **Event Notifications** | Bot channel embeds | Webhook embeds | **Configurable single path** (`WEBHOOK` or `BOT`) |
| **Discord Bot Required** | Yes (Token + Intents) | No | Yes (Token + Intents) |
| **Discord Webhook Required** | No | Yes (Webhook URL) | Yes (Webhook URL) |
| **Player Identity on Discord** | Single bot identity | Dynamic player avatar | **Dynamic player avatar** |
| **Discord Attachments in MC** | Yes (`[image.png]`) | Unsupported | Yes (`[image.png]`) |

---

## Architecture Overview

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

---

## Modular Configuration Architecture

MineBridge v1.4.3 organizes configuration across four specialized YAML files in `plugins/MineBridge/`:

- **`config.yml`**: Core settings, mode selection (`BOT`, `WEBHOOK`, `HYBRID`), connection credentials, master feature toggles, and server name.
- **`messages.yml`**: User-facing message templates for chat relay, player joins/leaves, server status, player lists, deaths, and advancements.
- **`events.yml`**: Event notification routing, channel overrides, embed toggles/styling, and category filters.
- **`advanced.yml`**: Advanced settings including cross-world chat routing (`chat-routing.cross-world`), bidirectional Markdown translation toggles, webhook identity/avatar, bot presence/activity, hybrid event delivery transport, integration toggles, and embed footers.

### Environment Variable Expansion

All sensitive credentials and channel IDs support runtime environment variable expansion:
```yaml
discord:
  bot-token: "${MINEBRIDGE_BOT_TOKEN}"
  channel-id: "${MINEBRIDGE_CHANNEL_ID}"
  webhook:
    url: "${DISCORD_WEBHOOK_URL}"
```
Resolved values are held in memory only and are never written to disk or logged.

### Automated Legacy Migration

Servers upgrading from single-file setups are automatically detected. A timestamped safety backup is created in `plugins/MineBridge/backups/`, and all 108 legacy settings are seamlessly mapped into the 4 modular files with zero data loss.

---

## Strict Privacy & Identity Protection

1. **Anti-Spoofing Identity**:
   The `{player}` placeholder **strictly** resolves to the real Minecraft account username (`player.getName()`). Nicknames (`{nickname}`) and display names (`{display_name}`) are provided separately to ensure Discord logs and moderation are never deceived by player nick changes.

2. **Placeholder Injection Defense**:
   PlaceholderAPI (`%...%`) expansion is **strictly evaluated on administrator configuration templates** before message insertion. User chat content (`{message}`) is never evaluated by PlaceholderAPI, preventing arbitrary variable execution or information leakage.

3. **Markdown Security**:
   Discord-to-Minecraft formatting strips raw `§` section signs from Discord messages, preventing unauthorized color injection or fake admin rank spoofing in-game. User chat to Discord escapes user-supplied Markdown and defuses `@everyone` and `@here` mass mentions.

---

## Defensive Soft-Dependency Architecture

MineBridge declares five optional soft-dependencies:
- **LuckPerms**: Context-aware group prefixes (`{prefix}`) and suffixes (`{suffix}`).
- **Vault**: Compatibility fallback for permissions and chat formatting.
- **EssentialsX**: Player nicknames (`{nickname}`) and display names (`{display_name}`).
- **Multiverse-Core**: Multi-world identifiers (`{world}`) and aliases (`{world_alias}`).
- **PlaceholderAPI**: Administrator template expansion for server metrics.

If none of these plugins are installed, MineBridge functions completely standalone with zero warnings and zero runtime overhead.

---

## Next Steps

- Proceed to the [Installation Guide](Installation) to configure your integration mode.
- Consult the [Configuration Reference](Configuration) for all modular YAML settings.
- Review [Features](Features) for in-depth technical details on Markdown translation and embeds.

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
