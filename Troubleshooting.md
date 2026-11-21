# Troubleshooting

This guide covers common issues that administrators may encounter while installing, configuring, and operating MineBridge v1.3.1.

---

## Table of Contents

1. [First-Time Startup & Recovery (INVALID_CONFIGURATION)](#1-first-time-startup--recovery-invalid_configuration)
2. [Discord Bot Connection Issues (BOT Mode)](#2-discord-bot-connection-issues-bot-mode)
3. [Webhook Mode Issues (WEBHOOK Mode)](#3-webhook-mode-issues-webhook-mode)
4. [Minecraft Chat Not Reaching Discord](#4-minecraft-chat-not-reaching-discord)
5. [Discord Messages Not Appearing in Minecraft](#5-discord-messages-not-appearing-in-minecraft)
6. [Missing Event Notifications](#6-missing-event-notifications)
7. [Optional Integration Diagnostics](#7-optional-integration-diagnostics)
8. [Modrinth Update Checker Issues](#8-modrinth-update-checker-issues)
9. [YAML Configuration Syntax Errors](#9-yaml-configuration-syntax-errors)
10. [Reporting Issues](#10-reporting-issues)

---

## 1. First-Time Startup & Recovery (INVALID_CONFIGURATION)

### Symptom
When installing MineBridge for the first time or starting with an empty configuration, the server console displays:

```text
[WARN] MineBridge configuration: Discord bot token is not configured
[WARN] MineBridge started without a valid Discord configuration (e.g. missing Discord token). Discord integration is disabled until a valid configuration is provided via /mb reload.
```

When checking `/mb status`, the Discord state reports `INVALID_CONFIGURATION`.

### Explanation
In MineBridge 1.3.1, missing credentials do **not** cause the plugin to disable itself or crash the server. Minecraft event listeners and in-game commands remain active, allowing administrators to configure the plugin without needing to restart the server.

### Solution
1. Open `plugins/MineBridge/config.yml`.
2. For **BOT** mode: Enter your bot token under `discord.bot-token` (or configure the `MINEBRIDGE_BOT_TOKEN` environment variable) and your text channel ID under `discord.channel-id`.
3. For **WEBHOOK** mode: Set `discord.mode: WEBHOOK` and enter your Discord webhook URL under `discord.webhook.url`.
4. Save the file.
5. In-game or from the server console, run:
   ```text
   /minebridge reload
   ```
6. Verify recovery with `/mb status`. The state should transition to `CONNECTED` (BOT mode) or `READY` (WEBHOOK mode).

---

## 2. Discord Bot Connection Issues (BOT Mode)

If `/mb status` reports `FAILED`, `CONNECTING`, or `NOT_STARTED` in BOT mode:

### Common Causes & Solutions

1. **Invalid Bot Token**:
   - Verify that you copied the **Bot Token** (not the Application ID or Client Secret) from the [Discord Developer Portal](https://discord.com/developers/applications).
   - Ensure there are no accidental spaces or line breaks around the token.
   - If using the `MINEBRIDGE_BOT_TOKEN` environment variable, verify that the server process has access to it.

2. **Privileged Gateway Intents**:
   - Navigate to your application in the Discord Developer Portal > **Bot**.
   - Under **Privileged Gateway Intents**, enable:
     - **Message Content Intent** (required for reading Discord chat into Minecraft)
     - **Server Members Intent**

3. **Bot Missing from Discord Server**:
   - Generate an OAuth2 invite URL with the `bot` scope and required permissions (`View Channel`, `Send Messages`, `Embed Links`, `Read Message History`).
   - Invite the bot to your Discord server and ensure it has access to the configured channel.

4. **Network and Firewall Restrictions**:
   - The server must allow outbound HTTPS and WebSocket traffic to `discord.com` and `gateway.discord.gg` over port 443.

---

## 3. Webhook Mode Issues (WEBHOOK Mode)

If `/mb status` reports `INVALID_WEBHOOK` or `INVALID_CONFIGURATION` in WEBHOOK mode:

### Common Causes & Solutions

1. **Malformed Webhook URL**:
   - Ensure the URL begins with `https://discord.com/api/webhooks/` or `https://discordapp.com/api/webhooks/`.
   - Never use placeholder values such as `https://discord.com/api/webhooks/your/webhook/url`.

2. **HTTP 429 Rate Limiting**:
   - Discord enforces rate limits on webhook endpoints (standard limit is 5 requests per 2 seconds per webhook).
   - MineBridge handles rate limits automatically with exponential backoff. However, under extreme chat volume, the internal 100-message buffer may fill up, resulting in dropped messages.
   - Check `/mb status` to inspect the `Outgoing dropped` metric.

3. **One-Way Limitations**:
   - Webhook mode is outbound-only (Minecraft → Discord). It cannot relay Discord messages back to Minecraft. If bidirectional chat is required, switch to `discord.mode: BOT`.

---

## 4. Minecraft Chat Not Reaching Discord

If players are chatting in Minecraft but messages do not appear in Discord:

### 1. Check Feature Toggle
Verify that chat relay is enabled in `config.yml`:

```yaml
features:
  chat-relay: true
```

### 2. Cross-World Chat Filtering (`chat.cross-world.mode`)
MineBridge 1.3.1 introduces cross-world chat filtering:

- **`GLOBAL`** (default): MineBridge checks if the message was delivered to all online players server-wide. If you use a local-chat plugin, faction chat, or town chat that restricts recipients, `ChatClassifier` rejects the message as non-global.
- **`PER_WORLD`**: Messages are relayed if delivered to all players in the sender's current world.
- **`FILTERED`**: Messages are relayed only if the sender's world is explicitly listed in `chat.cross-world.enabled-worlds`. If players are in an unlisted world (e.g. `world_nether`), their chat is intentionally ignored.

### 3. Strict Global Chat & Privacy Filtering
MineBridge's `ChatClassifier` strictly excludes the following to prevent private data leaks:
- Private whispers and commands (`/msg`, `/tell`, `/w`, `/r`).
- Channel-tagged chat starting with `[Party]`, `[Staff]`, `[Local]`, `[Faction]`, etc.
- Commands starting with `/`.
- Messages sent while the event was cancelled by another plugin.

> [!NOTE]
> The suppression of private, staff, and non-global chat is a deliberate security feature.

### 4. Sliding Window Deduplication
If an identical message is sent by the same player within a 2-second sliding window, `ChatDeduplicator` suppresses it to prevent dual-pipeline spam.

---

## 5. Discord Messages Not Appearing in Minecraft

*(Applicable to BOT mode only)*

If messages typed in Discord do not appear in Minecraft chat:

1. **Channel ID Mismatch**:
   - Confirm that `discord.channel-id` matches the exact channel ID where messages are being posted.
   - Right-click the channel in Discord (with Developer Mode enabled) and select **Copy Channel ID**.
2. **Channel Permissions**:
   - Ensure the bot has `View Channel` and `Read Message History` permissions in that channel.
3. **Bot Loop Prevention**:
   - MineBridge ignores messages sent by Discord bots (including itself and webhook bots) to prevent infinite message loops. Only human Discord users' messages are relayed.
4. **Minecraft Formatting Toggle**:
   - Verify that `messages.discord-to-minecraft-format` is configured properly.

---

## 6. Missing Event Notifications

If player joins, leaves, deaths, or advancements do not appear:

### Join / Leave Notifications
Check that both the feature toggle and discord event settings are enabled:

```yaml
features:
  join-leave-notifications: true

discord-events:
  enabled: true
  player-events:
    enabled: true
    join: true
    leave: true
    first-join: true
```

### Death Messages
Ensure death messages are enabled for Discord:

```yaml
death-messages:
  enabled: true
  discord:
    enabled: true
  categories:
    player-kill: true
    mob-kill: true
    fall: true
    lava: true
    fire: true
    drowning: true
    void: true
    explosion: true
    environmental: true
    other: true
```

### Advancement Announcements
Verify achievement settings:

```yaml
achievements:
  enabled: true
  discord:
    enabled: true
  challenges:
    enabled: true
```

### Event Channel Overrides
If `join-leave-channel-id`, `death-channel-id`, or `achievement-channel-id` contain an invalid channel ID, those notifications may fail. Leave them empty (`""`) to inherit the primary `discord.channel-id`.

---

## 7. Optional Integration Diagnostics

MineBridge integrates optionally with 5 plugins:

| Plugin | Diagnostic Checklist |
|---|---|
| **LuckPerms** | Check `/mb status`. If `LuckPerms: Unavailable` is displayed, verify LuckPerms is installed and loaded before MineBridge. Prefixes use `{prefix}` and suffixes use `{suffix}`. |
| **Vault** | Vault serves as a chat prefix fallback when LuckPerms is not installed. Ensure a compatible permission/chat provider (e.g. PermissionsEx, UltraPermissions) is registered with Vault's `ServicesManager`. |
| **EssentialsX** | Used for `{nickname}` and `{display_name}`. Real account username `{player}` is always preserved for moderation. Private whispers (`/msg`) and muted players are intentionally suppressed. |
| **Multiverse-Core** | Provides `{world_alias}`. If Multiverse is not installed, `{world_alias}` falls back to the Bukkit world name (`{world}`). |
| **PlaceholderAPI** | Placeholders `%...%` are resolved **strictly** on administrator message templates (e.g. `messages.chat-format`), never on user chat (`{message}`). If `%...%` appears unresolved, verify that PlaceholderAPI is enabled and the relevant expansion is installed (`/papi ecloud download <expansion>`, followed by `/papi reload`). |

---

## 8. Modrinth Update Checker Issues

If update checking does not work as expected:

1. **Update Checker Toggle**:
   - Ensure `update-checker.enabled: true` is set in `config.yml`.
2. **Startup-Only Execution**:
   - The update checker executes **only once** during plugin initialization. It does not periodically poll Modrinth.
3. **Firewall / Network Access**:
   - Outbound HTTPS access to `api.modrinth.com` is required. If blocked, an informative warning is logged to console, but core plugin operations continue unaffected.
4. **Notification Visibility**:
   - Update alerts in-game are sent exclusively to online players who possess the `minebridge.admin` permission (OP by default).

---

## 9. YAML Configuration Syntax Errors

Invalid YAML syntax will cause `/mb reload` to fail, leaving the previous configuration active:

- **Tabs vs. Spaces**: YAML strictly forbids tabs. Use 2 spaces per indentation level.
- **Unescaped Quotes**: If message templates contain single or double quotes, ensure they are properly matched or escaped.
- **Malformed Placeholders**: Ensure placeholders match the exact documented syntax (e.g. `{player}`, `{message}`, `{world}`, `{prefix}`).

Example of valid syntax:

```yaml
messages:
  chat-format: "{prefix}{player}: {message}"
  join: "&a+ &7{player} joined the server"
```

---

## 10. Reporting Issues

If an issue persists after reviewing this guide:

1. Gather diagnostic information:
   - Run `/mb status` and note the output.
   - Run `/version` and `/version MineBridge`.
   - Collect recent server console logs (scrubbing any bot tokens or webhook URLs).
2. Check existing issues or submit a bug report:
   - [MineBridge GitHub Issues](https://github.com/aridrochatterjee/Minebridge/issues)

---

## Related Documentation

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Features](Features)
- [Compatibility](Compatibility)
- [Commands & Permissions](Commands-and-Permissions)
- [Frequently Asked Questions](FAQ)

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/aridrochatterjee/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
