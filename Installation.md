# Installation Guide

This guide walks you through installing and configuring MineBridge on your Minecraft server.

---

## Prerequisites

Before installing MineBridge, make sure you have:

- A Minecraft Java Edition server running **Java 21 or newer**.
- Compatible server software: **Paper 1.20+** (recommended) or Purpur; Spigot is supported as an API-compatible target.
- A Discord server where you have administrative permissions to create a bot or manage webhooks.

---

## Step 1 — Download MineBridge

Download the latest release JAR (`MineBridge-1.3.1.jar`) from official sources:

- [Modrinth](https://modrinth.com/plugin/minebridge)
- [GitHub Releases](https://github.com/aridrochatterjee/Minebridge/releases)

---

## Step 2 — Place JAR in Plugins Folder

1. Stop your Minecraft server (or upload while running if your host supports hot-deployment).
2. Navigate to your server's root directory and open the `plugins/` folder.
3. Copy `MineBridge-1.3.1.jar` into `plugins/`.
4. Start your server.

---

## Step 3 — First-Time Startup & Lifecycle

MineBridge features a resilient, decoupled initialization architecture. On first boot:

1. **Automatic Configuration Generation**:
   - If `plugins/MineBridge/config.yml` does not exist, MineBridge automatically generates a fully documented default configuration.
2. **Safe Default State (`INVALID_CONFIGURATION`)**:
   - Because the default configuration has an empty bot token and channel ID, MineBridge logs an actionable console warning:
     ```text
     MineBridge started without a valid Discord configuration (e.g. missing Discord token). Discord integration is disabled until a valid configuration is provided via /mb reload.
     ```
   - **The plugin is NOT disabled.** Unlike legacy plugins, MineBridge remains 100% active. All in-game listeners, commands (`/mb`), and optional integrations are fully initialized.
3. **Verify in Console**:
   Run `/plugins` in console or in-game. `MineBridge` will appear in green as an enabled, active plugin.

---

## Step 4 — Choose Your Integration Mode

Decide which integration mode fits your server needs:

```
                  Which Integration Mode Do You Need?
                                   │
         ┌─────────────────────────┴─────────────────────────┐
         ▼                                                   ▼
   BOT Mode (Default)                                  WEBHOOK Mode
   • Bidirectional (MC ↔ Discord)                     • Outbound-only (MC → Discord)
   • Rich Discord embeds                              • Fast HTTP delivery via OkHttp
   • Needs Discord Bot & Token                        • No Discord bot required
   • Needs Message Content Intent                     • Just a Discord Webhook URL
```

### Option A: BOT Mode Setup (Two-Way Chat & Embeds)

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and click **New Application**.
2. Navigate to the **Bot** tab:
   - Click **Reset Token** to copy your bot token.
   - Under **Privileged Gateway Intents**, enable **Message Content Intent** (required to read incoming Discord messages).
3. Invite the bot to your Discord server:
   - Go to **OAuth2** → **URL Generator**.
   - Select the `bot` scope.
   - Select permissions: `View Channels`, `Send Messages`, `Embed Links`, `Read Message History`.
   - Open the generated URL in your browser and authorize the bot for your Discord server.
4. Obtain your channel ID:
   - Enable Developer Mode in Discord (*User Settings* → *Advanced* → *Developer Mode*).
   - Right-click your desired text channel and select **Copy Channel ID**.
5. Edit `plugins/MineBridge/config.yml`:
   ```yaml
   discord:
     mode: BOT
     bot-token: "YOUR_DISCORD_BOT_TOKEN_HERE" # Or use env var MINEBRIDGE_BOT_TOKEN
     channel-id: "123456789012345678"
   server:
     name: "Survival SMP"
   ```

### Option B: WEBHOOK Mode Setup (Outbound Only)

1. In Discord, open **Channel Settings** for the target text channel.
2. Navigate to **Integrations** → **Webhooks** → **New Webhook**.
3. Name your webhook (e.g. `Server Relay`) and click **Copy Webhook URL**.
4. Edit `plugins/MineBridge/config.yml`:
   ```yaml
   discord:
     mode: WEBHOOK
     webhook:
       url: "https://discord.com/api/webhooks/123456789012345678/abcdefg_hijk..."
       username: "{prefix}{player}"
       avatar-url: "https://mc-heads.net/avatar/{player}/100"
   server:
     name: "Survival SMP"
   ```

---

## Step 5 — Apply Configuration with `/mb reload`

After editing `config.yml`, apply your changes live **without restarting the server**:

```text
/minebridge reload
```
*(Or use the alias `/mb reload`)*

MineBridge validates the new configuration. If valid:
- **BOT Mode**: Initializes JDA, establishes the Discord gateway connection, starts background tasks, and transitions to `CONNECTED`.
- **WEBHOOK Mode**: Starts the background webhook worker thread and transitions to `READY`.

Run `/mb status` to verify your active connection:

```text
MineBridge Status:
Mode: BOT
Discord: CONNECTED
Configured channel: Available
Outgoing queue: 0/100
Outgoing dropped: 0
LuckPerms: Available
Plugin uptime: 5m 22s
Chat relay: Enabled
Join/leave notifications: Enabled
```

---

## Step 6 — (Optional) Add Third-Party Plugins

MineBridge automatically detects and integrates with the following plugins if present:
- **LuckPerms**: For group prefixes and suffixes (`{prefix}`, `{suffix}`).
- **Vault**: Compatibility fallback for permissions and chat formatting.
- **EssentialsX**: For player nicknames (`{nickname}`).
- **Multiverse-Core**: For world aliases (`{world_alias}`).
- **PlaceholderAPI**: For expanding `%...%` placeholders in templates.

Install any of these plugins into your `plugins/` directory and run `/mb reload`.

---

## Next Steps

- Consult the [Configuration Guide](Configuration) for complete YAML settings, cross-world chat options, and template customization.
- View [Commands & Permissions](Commands-and-Permissions) for available administrative commands.
- See [Troubleshooting](Troubleshooting) if you experience connection issues.
