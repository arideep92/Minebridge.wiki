# Installation Guide

This guide walks you through installing, configuring, and verifying MineBridge v1.4.3 on your Minecraft server.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1 — Download MineBridge](#step-1--download-minebridge)
3. [Step 2 — Install Plugin JAR](#step-2--install-plugin-jar)
4. [Step 3 — First-Time Startup Lifecycle](#step-3--first-time-startup-lifecycle)
5. [Step 4 — Choose and Configure Your Integration Mode](#step-4--choose-and-configure-your-integration-mode)
   - [Option A: BOT Mode Setup (Two-Way Chat & Events)](#option-a-bot-mode-setup-two-way-chat--events)
   - [Option B: WEBHOOK Mode Setup (One-Way Outbound Delivery)](#option-b-webhook-mode-setup-one-way-outbound-delivery)
   - [Option C: HYBRID Mode Setup (Best of Both Worlds)](#option-c-hybrid-mode-setup-best-of-both-worlds)
6. [Step 5 — Apply Configuration with /mb reload](#step-5--apply-configuration-with-mb-reload)
7. [Step 6 — (Optional) Add Third-Party Plugins](#step-6--optional-add-third-party-plugins)
8. [Troubleshooting Initial Connection](#troubleshooting-initial-connection)
9. [Next Steps](#next-steps)

---

## Prerequisites

Before installing MineBridge, ensure you have:

- **Java Runtime**: **Java 21** or newer. Verify with `java -version`.
- **Minecraft Server**: **Paper 1.20+** (recommended) or Purpur; Spigot 1.20.6 is supported as an API-compatible target.
- **Discord Permissions**: Administrative access to a Discord server to create a bot application or generate webhooks.
- **Network Access**: Outbound HTTPS connectivity to `discord.com`, `discordapp.com`, and `api.modrinth.com`.

---

## Step 1 — Download MineBridge

Download the latest release JAR (`MineBridge-1.4.3.jar`) from official distribution channels:

- [Modrinth](https://modrinth.com/plugin/minebridge)
- [GitHub Releases](https://github.com/arideep92/Minebridge/releases)

---

## Step 2 — Install Plugin JAR

1. Safely stop your Minecraft server (or upload while running if hot-deployment is supported).
2. Navigate to your server's root directory and locate the `plugins/` directory.
3. Place `MineBridge-1.4.3.jar` directly into `plugins/`.
4. Start your server.

---

## Step 3 — First-Time Startup Lifecycle

MineBridge features a resilient, decoupled initialization architecture:

```
Server Starts
     │
     ▼
Save Modular Configs (config.yml, messages.yml, events.yml, advanced.yml)
     │
     ▼
Register Commands (/mb) & Minecraft Listeners
     │
     ▼
Validate Configuration Candidate
     ├── Valid Token/Webhook ───► Start Active Services ───► CONNECTED / READY
     └── Missing / Empty Token ──► Log Actionable Warning ─► INVALID_CONFIGURATION
                                      │
                                      ▼
                        Plugin Remains 100% Enabled
                        Minecraft Features Active
                        Admins configure credentials & run /mb reload
```

1. **Automatic Configuration Generation**:
   MineBridge automatically generates four modular configuration files in `plugins/MineBridge/`:
   - `config.yml` — Core mode, connection tokens, and feature toggles.
   - `messages.yml` — Chat relay, player, death, and advancement templates.
   - `events.yml` — Notification routing, channel overrides, and embed styling.
   - `advanced.yml` — Cross-world chat routing, Markdown formatting translation, webhook identity/avatar, bot presence, and integrations.

2. **Safe Default State (`INVALID_CONFIGURATION`)**:
   Because `discord.bot-token` is empty by default, MineBridge logs an informative console warning:
   ```text
   MineBridge started without a valid Discord configuration (e.g. missing Discord token). Discord integration is disabled until a valid configuration is provided via /mb reload.
   ```
   **The plugin is NOT disabled.** In-game commands (`/mb`), listeners, and optional integrations remain 100% active.

3. **Verify in Console**:
   Run `/plugins`. `MineBridge` will appear in green as an enabled plugin.

---

## Step 4 — Choose and Configure Your Integration Mode

Decide which integration mode fits your server needs:

### Option A: BOT Mode Setup (Two-Way Chat & Events)

BOT mode connects to Discord's Gateway API using JDA. It provides bidirectional chat (Minecraft ↔ Discord) and outbound embed events.

1. **Create Discord Bot Application**:
   - Go to the [Discord Developer Portal](https://discord.com/developers/applications) and click **New Application**.
   - Name your application (e.g. `Server Bridge`).
2. **Configure Bot Token & Intents**:
   - Navigate to the **Bot** tab on the left sidebar.
   - Click **Reset Token** to copy your bot token.
   - Scroll down to **Privileged Gateway Intents** and enable **Message Content Intent** (required to read incoming Discord chat).
   - Also enable **Server Members Intent**.
3. **Invite Bot to Your Server**:
   - Go to **OAuth2** → **URL Generator**.
   - Under **Scopes**, select `bot`.
   - Under **Bot Permissions**, select: `View Channels`, `Send Messages`, `Embed Links`, `Read Message History`.
   - Copy the generated URL, open it in your browser, and authorize the bot for your Discord server.
4. **Copy Channel ID**:
   - In Discord, enable Developer Mode (*User Settings* → *Advanced* → *Developer Mode*).
   - Right-click your desired bridge text channel and click **Copy Channel ID**.
5. **Configure `plugins/MineBridge/config.yml`**:
   ```yaml
   discord:
     mode: BOT
     bot-token: "YOUR_DISCORD_BOT_TOKEN_HERE" # Or use "${MINEBRIDGE_BOT_TOKEN}"
     channel-id: "123456789012345678"
   server:
     name: "Survival SMP"
   ```

---

### Option B: WEBHOOK Mode Setup (One-Way Outbound Delivery)

WEBHOOK mode uses asynchronous HTTP requests via OkHttp. No Discord bot account, bot token, or gateway intent is required.

> [!NOTE]
> Webhook mode is strictly outbound (Minecraft → Discord). Discord messages cannot be relayed into Minecraft.

1. In your Discord server, open **Channel Settings** for the target text channel.
2. Navigate to **Integrations** → **Webhooks** → **New Webhook**.
3. Name your webhook (e.g. `Server Relay`) and click **Copy Webhook URL**.
4. Configure `plugins/MineBridge/config.yml`:
   ```yaml
   discord:
     mode: WEBHOOK
     webhook:
       url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."
   server:
     name: "Survival SMP"
   ```
5. *(Optional)* Webhook display name and avatar URL can be customized in `advanced.yml` (the default `avatar-url` uses `{player}` so both online and cracked/offline accounts work automatically):
   ```yaml
   webhook:
     username: "{prefix}{player}"
     avatar-url: "https://mc-heads.net/avatar/{player}/100"
   ```

---

### Option C: HYBRID Mode Setup (Best of Both Worlds)

HYBRID mode combines the high-fidelity visual appeal of webhooks for outbound chat with the bidirectional capabilities of a Discord bot gateway:

- **Minecraft → Discord**: Webhook delivers player messages using dynamic player skin head avatars (`https://mc-heads.net/avatar/{player}/100`) and custom display names. The Bot NEVER sends outbound player chat, preventing duplicate messages.
- **Discord → Minecraft**: Bot gateway listens to the configured Discord channel and relays chat messages into Minecraft. Bot messages and Webhook messages are automatically filtered out, preventing feedback loops.
- **Event Notifications**: Player joins, leaves, deaths, advancements, and server lifecycle embeds are delivered via **exactly one** configured transport path (`discord.hybrid.event-delivery: WEBHOOK | BOT`, default: `WEBHOOK`).
- **Failure Resilience**: Webhook delivery and Bot gateway reception operate independently. If the bot disconnects, outbound player chat continues uninterrupted. If the webhook rate-limits, inbound chat continues uninterrupted.

1. Follow **Option A** to create a Discord bot and obtain your `bot-token` and `channel-id`.
2. Follow **Option B** to create a Discord webhook in that same channel and copy your `webhook.url`.
3. Configure `plugins/MineBridge/config.yml`:
   ```yaml
   discord:
     mode: HYBRID
     bot-token: "YOUR_DISCORD_BOT_TOKEN_HERE" # Or use "${MINEBRIDGE_BOT_TOKEN}"
     channel-id: "123456789012345678"
     webhook:
       url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."
   server:
     name: "Survival SMP"
   ```
4. *(Optional)* In `advanced.yml`, configure event delivery transport:
   ```yaml
   hybrid:
     event-delivery: WEBHOOK # WEBHOOK (default) or BOT
   ```

---

## Step 5 — Apply Configuration with `/mb reload`

After editing your configuration, apply your changes live **without restarting the server**:

```text
/minebridge reload
```
*(Or use the shorter alias `/mb reload`)*

MineBridge validates the new candidate in memory. If valid, it initializes the Discord services and commits the snapshot:
- **BOT Mode**: Establishes gateway handshake, registers message listeners, and transitions to `CONNECTED`.
- **WEBHOOK Mode**: Starts background HTTP delivery worker and transitions to `READY`.
- **HYBRID Mode**: Starts the webhook worker, connects the Discord bot gateway, and transitions to `CONNECTED` (Bot) and `READY` (Webhook).

Verify your active connection by running:
```text
/minebridge status
```

In HYBRID mode, `/mb status` displays dual-state diagnostics:
```text
MineBridge Status:
Mode: HYBRID
Discord bot: CONNECTED
Configured channel: Available
Webhook status: READY
Webhook destination: Valid
Outgoing queue: 0/100
Outgoing dropped: 0
LuckPerms: Available
Plugin uptime: 5m 22s
Chat relay: Enabled
Join/leave notifications: Enabled
```

---

## Step 6 — (Optional) Add Third-Party Plugins

MineBridge automatically detects and integrates with the following plugins if present in `plugins/`:

- **LuckPerms**: Group prefixes (`{prefix}`) and suffixes (`{suffix}`).
- **Vault**: Compatibility fallback for permissions and chat formatting.
- **EssentialsX**: Player nicknames (`{nickname}`) and display names (`{display_name}`).
- **Multiverse-Core**: Multi-world aliases (`{world_alias}`) and scoping.
- **PlaceholderAPI**: Administrator template expansion (`%...%`).

Simply place any of these plugins into `plugins/` and run `/mb reload`.

---

## Troubleshooting Initial Connection

| Symptom / State | Likely Cause | Solution |
|---|---|---|
| `INVALID_CONFIGURATION` | Missing `bot-token`, `channel-id`, or `webhook.url`. | Open `config.yml`, fill in required credentials, and execute `/mb reload`. |
| `FAILED` (BOT/HYBRID) | Invalid bot token or disabled **Message Content Intent**. | Verify token in Discord Developer Portal. Toggle **Message Content Intent** ON under *Bot* settings. |
| `CONNECTING` indefinitely | Server cannot reach Discord gateway. | Verify outbound network firewall allows HTTPS/WSS to `discord.com` on port 443. |
| `INVALID_WEBHOOK` | Webhook URL is malformed. | Ensure URL begins with `https://discord.com/api/webhooks/` or `https://discordapp.com/api/webhooks/`. |
| Outgoing dropped > 0 | Discord HTTP 429 rate limit or queue overflow. | Normal during extreme chat spikes. MineBridge automatically retries with backoff. |

---

## Next Steps

- Consult the [Configuration Reference](Configuration) for all modular YAML keys.
- Read [Features](Features) for in-depth Markdown translation and embed customization.
- Check [Commands & Permissions](Commands-and-Permissions) for available commands.

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
