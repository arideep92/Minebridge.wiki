# Troubleshooting

This guide covers common issues, error messages, and solutions for administrators installing, configuring, and operating MineBridge v1.4.3.

---

## Table of Contents

1. [First-Time Startup & Recovery (INVALID_CONFIGURATION)](#1-first-time-startup--recovery-invalid_configuration)
2. [Discord Bot Connection Issues (BOT & HYBRID Modes)](#2-discord-bot-connection-issues-bot--hybrid-modes)
3. [Webhook Delivery Issues (WEBHOOK & HYBRID Modes)](#3-webhook-delivery-issues-webhook--hybrid-modes)
4. [Chat Synchronization Not Working](#4-chat-synchronization-not-working)
5. [Discord Messages Not Appearing in Minecraft](#5-discord-messages-not-appearing-in-minecraft)
6. [Missing Event Notifications](#6-missing-event-notifications)
7. [Incorrect or Missing Player Avatars](#7-incorrect-or-missing-player-avatars)
8. [Formatting & Markdown Translation Issues](#8-formatting--markdown-translation-issues)
9. [Optional Integration Diagnostics](#9-optional-integration-diagnostics)
10. [Update Checker Failures](#10-update-checker-failures)
11. [Configuration Validation Errors](#11-configuration-validation-errors)
12. [Reporting Issues](#12-reporting-issues)

---

## 1. First-Time Startup & Recovery (INVALID_CONFIGURATION)

### Symptom
On a fresh installation or startup with unconfigured credentials, the server console displays:

```text
[WARN] MineBridge configuration: discord.bot-token is required when discord.mode is BOT.
[WARN] MineBridge started without a valid Discord configuration (e.g. missing Discord token). Discord integration is disabled until a valid configuration is provided via /mb reload.
```

Checking `/mb status` reports `INVALID_CONFIGURATION`.

### Explanation
In MineBridge v1.4.3, missing credentials do **not** disable the plugin or crash the server. Minecraft event listeners and in-game commands remain active, allowing administrators to configure the plugin without restarting the server.

### Solution
1. Open `plugins/MineBridge/config.yml`.
2. Enter your credentials according to your chosen mode:
   - **BOT Mode**: Enter `discord.bot-token` and `discord.channel-id`.
   - **WEBHOOK Mode**: Set `discord.mode: WEBHOOK` and enter `discord.webhook.url`.
   - **HYBRID Mode**: Set `discord.mode: HYBRID`, enter `discord.bot-token`, `discord.channel-id`, and `discord.webhook.url`.
3. Save the file.
4. In-game or from the server console, run:
   ```text
   /minebridge reload
   ```
5. Check `/mb status`. The state will transition to `CONNECTED` (BOT) or `READY` (WEBHOOK/HYBRID).

---

## 2. Discord Bot Connection Issues (BOT & HYBRID Modes)

If `/mb status` reports `FAILED`, `CONNECTING`, or `NOT_STARTED`:

### Common Causes & Actual Error Messages

1. **`FAILED` — Invalid or Revoked Bot Token**:
   - Console: `LoginException: The provided token is invalid!`
   - **Fix**: Re-copy the **Bot Token** from the [Discord Developer Portal](https://discord.com/developers/applications) under **Bot** → **Reset Token**. Ensure there are no leading or trailing spaces.

2. **`FAILED` — Missing Privileged Gateway Intent**:
   - Console: `Error response [4014]: Disallowed intent(s)...`
   - **Fix**: In the Discord Developer Portal, navigate to your application > **Bot**. Under **Privileged Gateway Intents**, enable:
     - **Message Content Intent** (Mandatory to read Discord chat into Minecraft)
     - **Server Members Intent**

3. **`CONNECTING` Indefinitely / `DISCONNECTED`**:
   - The bot cannot establish a WebSocket connection to `gateway.discord.gg`.
   - **Fix**: Check server firewall rules. Allow outbound TCP port 443 traffic to `discord.com` and `gateway.discord.gg`.

4. **Bot Missing from Discord Server**:
   - If the bot cannot find the channel (`Configured channel: Unavailable` in `/mb status`):
   - **Fix**: Generate an OAuth2 invite URL with scope `bot` and permissions (`View Channel`, `Send Messages`, `Embed Links`, `Read Message History`). Invite the bot to your server.

---

## 3. Webhook Delivery Issues (WEBHOOK & HYBRID Modes)

If `/mb status` reports `INVALID_WEBHOOK` or `INVALID_CONFIGURATION` for webhooks:

### Common Causes & Solutions

1. **`INVALID_WEBHOOK` — Malformed Webhook URL**:
   - Console: `discord.webhook.url must be a valid Discord webhook URL`
   - **Fix**: Webhook URLs must begin with `https://discord.com/api/webhooks/` or `https://discordapp.com/api/webhooks/`. Never use placeholder text like `https://discord.com/api/webhooks/your/webhook/url`.

2. **HTTP 429 Rate Limiting**:
   - Discord limits webhooks to 5 requests per 2 seconds.
   - MineBridge automatically handles rate limits using exponential backoff and JSON `retry_after` headers. Under extreme chat spikes, excess messages are dropped to protect server memory. Check the `Outgoing dropped` counter in `/mb status`.

3. **One-Way Webhook Limitation**:
   - Webhook mode is outbound-only. If you require bidirectional chat, switch to `discord.mode: HYBRID` or `discord.mode: BOT`.

---

## 4. Chat Synchronization Not Working

If players chat in Minecraft but messages do not appear in Discord:

### 1. Check Feature Toggle
Verify in `plugins/MineBridge/config.yml`:
```yaml
features:
  chat-relay: true
```

### 2. Cross-World Scoping (`chat-routing.cross-world`)
Check `advanced.yml`:
- **`GLOBAL`** (default): Messages only relay if delivered to all online players server-wide. If another plugin (e.g. Towny, Factions, Herochat, local proximity chat) restricts recipients, `ChatClassifier` rejects it as non-global.
- **`PER_WORLD`**: Messages relay if delivered to all players in the sender's current world.
- **`FILTERED`**: Messages only relay if the sender's world is listed in `enabled-worlds`. If players are in an unlisted world, chat is intentionally ignored.

### 3. Strict Global Chat & Privacy Filtering
MineBridge's `ChatClassifier` deliberately filters out:
- Whisper commands (`/msg`, `/tell`, `/w`, `/r`).
- Tagged messages starting with `[Party]`, `[Staff]`, `[Local]`, `[Faction]`, etc.
- Commands starting with `/`.
- Messages cancelled by another plugin.

> [!NOTE]
> The suppression of private, staff, and non-global chat is a deliberate security feature, not a bug.

### 4. Sliding-Window Deduplication
Identical messages sent by the same player within a 2-second sliding window are suppressed by `ChatDeduplicator` to prevent duplicate broadcasts across dual pipelines.

---

## 5. Discord Messages Not Appearing in Minecraft

*(Applicable to BOT and HYBRID modes)*

1. **Channel ID Mismatch**:
   - Verify that `discord.channel-id` in `config.yml` exactly matches the channel Snowflake ID.
2. **Channel Permissions**:
   - Verify the bot has `View Channel` and `Read Message History` permissions in that channel.
3. **Bot & Webhook Filtering**:
   - MineBridge intentionally ignores messages sent by bots (including itself and webhook bots) to prevent message loops. Only real Discord users' messages are relayed.
4. **Message Content Intent**:
   - If the bot receives message events but cannot read text content (appears blank in Minecraft), verify that **Message Content Intent** is enabled in the Discord Developer Portal.

---

## 6. Missing Event Notifications

If player joins, leaves, deaths, or advancements do not appear:

### Join / Leave Notifications
Check `config.yml` and `events.yml`:
```yaml
# config.yml
features:
  join-leave: true

# events.yml
player-events:
  enabled: true
  join: true
  leave: true
  first-join: true
  embeds:
    enabled: true
```

### Death Messages
Check `config.yml` and `events.yml`:
```yaml
# config.yml
features:
  deaths: true

# events.yml
deaths:
  enabled: true
  discord:
    enabled: true
  categories:
    player-kill: true
    mob-kill: true
    fall: true
    # ensure relevant category is true
```

### Advancement Announcements
Check `config.yml` and `events.yml`:
```yaml
# config.yml
features:
  advancements: true

# events.yml
advancements:
  enabled: true
  discord:
    enabled: true
```

### Event Channel Overrides
If `channel-id` in `events.yml` has an invalid ID, event embeds will fail to send. Leave it empty (`""`) to inherit the primary `discord.channel-id`.

---

## 7. Incorrect or Missing Player Avatars

If player head avatars appear as default Steve or fail to load:

1. **Network Connectivity to Avatar Provider**:
   - MineBridge resolves player avatars from `https://mc-heads.net`. Verify that your server firewall allows outbound HTTPS to `mc-heads.net`.
2. **Avatar URL Template in `advanced.yml`**:
   - Ensure `webhook.avatar-url` is valid (default uses `{player}` for online and cracked/offline compatibility):
     ```yaml
     webhook:
       avatar-url: "https://mc-heads.net/avatar/{player}/100"
     ```
3. **Offline / Cracked Mode Servers (`online-mode=false`)**:
   - Do not use UUID-only templates such as `{uuid}` on offline-mode servers, because offline UUIDs do not match Mojang skin records. Keep the default name-based template (`https://mc-heads.net/avatar/{player}/100`) so cracked/offline accounts resolve player skins cleanly.

---

## 8. Formatting & Markdown Translation Issues

1. **Colors Not Translating to Discord**:
   - Discord plain messages do not support arbitrary text colors. MineBridge converts formatting styles (`&l` bold, `&o` italic, `&n` underline, `&m` strike, `&k` spoiler) into Discord Markdown, while normalizing color codes away.
2. **Formatting Disabled**:
   - Verify that `formatting.minecraft-to-discord.format-conversion: true` is set in `advanced.yml`.
3. **Discord Users Unable to Use Color Codes**:
   - By security design, MineBridge strips raw `§` section signs from incoming Discord messages to prevent color injection and admin rank spoofing in Minecraft.

---

## 9. Optional Integration Diagnostics

| Plugin | Diagnostic Checklist |
|---|---|
| **LuckPerms** | Check `/mb status`. If `LuckPerms: Unavailable`, ensure LuckPerms is installed. Verify groups have prefixes configured. Prefixes use `{prefix}` and suffixes use `{suffix}`. |
| **Vault** | Serves as fallback when LuckPerms is absent. Ensure a compatible permission/chat provider is registered with Vault's `ServicesManager`. |
| **EssentialsX** | Used for `{nickname}` and `{display_name}`. Real username `{player}` is always preserved for moderation. Private whispers are never forwarded. |
| **Multiverse-Core** | Provides `{world_alias}`. Falls back to Bukkit world name (`{world}`) if Multiverse is absent. |
| **PlaceholderAPI** | Expands `%...%` placeholders **strictly** on administrator configuration templates, never on player chat text (`{message}`). If unresolved, verify expansion is installed (`/papi ecloud download <expansion>`, `/papi reload`). |

---

## 10. Update Checker Failures

1. **Check Toggle**: Verify `update-checker.enabled: true` in `config.yml`.
2. **Startup-Only**: The update checker runs **once** during startup; it does not periodically poll.
3. **Firewall**: Requires outbound HTTPS access to `api.modrinth.com`. If blocked, a non-fatal warning is logged to console.
4. **Permissions**: Update alerts are displayed only to online players possessing the `minebridge.admin` permission.

---

## 11. Configuration Validation Errors

If `/mb reload` fails, look for actionable validation errors:

- **`Environment variable 'VAR' is not set.`**: A `${VAR}` placeholder was used in configuration, but the environment variable does not exist. Use `${VAR:default_value}` to provide a fallback.
- **`discord.channel-id must be a valid 17-20 digit Snowflake ID.`**: Channel ID contains non-numeric characters or incorrect length.
- **`discord.webhook.url must be a valid Discord webhook URL`**: Webhook URL is malformed or invalid protocol.

---

## 12. Reporting Issues

If an issue persists:
1. Run `/mb status` and note the output.
2. Run `/version` and `/version MineBridge`.
3. Collect server console logs (scrubbing sensitive bot tokens or webhook URLs).
4. Open an issue on [MineBridge GitHub Issues](https://github.com/arideep92/Minebridge/issues).

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/arideep92/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
