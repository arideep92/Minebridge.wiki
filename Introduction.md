# Introduction

## What is MineBridge?

MineBridge is a lightweight, reliable Minecraft server plugin designed to integrate Minecraft servers with Discord. It provides seamless chat synchronization and structured event notifications to keep your Discord community connected with in-game activity.

Starting in version 1.3.0 and refined in version 1.3.1, MineBridge supports two distinct integration architectures: **BOT Mode** (bidirectional relay via JDA 5) and **WEBHOOK Mode** (outbound HTTP webhooks via OkHttp).

---

## Why MineBridge?

Many Discord integration plugins are heavy, tightly coupled, or prone to crashing the server when credentials are misconfigured. MineBridge was engineered from the ground up with a focus on reliability, security, and administrative simplicity:

- **Decoupled Startup Architecture**: If Discord credentials are empty or temporarily unavailable, MineBridge **never** disables itself or halts the server. Minecraft-side features and administrative commands stay fully operational. Administrators can configure credentials and run `/mb reload` to connect Discord on the fly.
- **Strict Privacy Guarantees**: A multi-stage chat classifier ensures that private whispers (`/msg`), staff chat, faction channels, party chat, and local proximity messages are strictly excluded from Discord.
- **100% Standalone with Modular Integrations**: MineBridge carries zero mandatory dependencies. When popular plugins (LuckPerms, Vault, EssentialsX, Multiverse-Core, PlaceholderAPI) are present, it activates modular runtime adapters with graceful fallbacks.
- **Memory & Rate-Limit Protection**: Bounded FIFO queues and automatic Discord HTTP 429 backoff handling protect your server's memory and prevent Discord API bans during high-traffic spikes.

---

## Core Subsystems

### 1. Dual Integration Modes
- **BOT Mode**: Bidirectional Minecraft ↔ Discord chat relay, command-driven status diagnostics, and rich event embeds powered by JDA 5.
- **WEBHOOK Mode**: Outbound-only Minecraft → Discord delivery using asynchronous HTTP webhooks. Requires no Discord bot application, bot token, or privileged gateway intents.

### 2. Player Activity & Event Announcements
- **Player Connections**: Join, leave, and first-time player welcome embeds.
- **Death Messages**: Fine-grained death classification across 10 categories (player kills, mob kills, fall, lava, void, explosions, environmental, etc.) with custom Minecraft chat broadcasting and Discord embeds.
- **Advancements & Challenges**: Tier-aware announcements for story advancements and challenge completions.

### 3. Cross-World Scoping & Privacy Filtering
- Configurable chat modes: `GLOBAL`, `PER_WORLD`, and `FILTERED`.
- Recipient audience verification and message deduplication sliding windows (`ChatDeduplicator`).

### 4. Modular Soft Dependencies
- **LuckPerms**: Context-aware prefix (`{prefix}`) and suffix (`{suffix}`) resolution.
- **Vault**: Compatibility fallback for alternative permission and chat managers.
- **EssentialsX**: Player nicknames (`{nickname}`) with account username spoof protection (`{player}`).
- **Multiverse-Core**: Custom world aliases (`{world_alias}`) and world names (`{world}`).
- **PlaceholderAPI**: Administrator template placeholder expansion with strict injection prevention.

---

## Project Philosophy

1. **Lightweight & Fast**: Non-blocking asynchronous I/O; no third-party library shading bloat; zero impact on main-thread server ticks.
2. **Fail-Safe Operation**: Third-party plugin exceptions or network drops are caught and contained; MineBridge never crashes your server.
3. **Privacy First**: Sensitive credentials are automatically masked; private player messages never leak to Discord.

---

**Next Steps:**
- Review the [Requirements](Requirements) to ensure your server environment is ready.
- Follow the [Installation Guide](Installation) to install and configure MineBridge.
