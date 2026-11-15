<html><head></head><body><h1><span>MineBridge Compatibility</span></h1><p><span>MineBridge is designed for Minecraft Java Edition servers running Bukkit-compatible server software.</span></p><p><span>This page documents the supported platforms, Java requirements, and compatibility information for MineBridge v1.2.0.</span></p><div><hr></div><h2><span>1. Supported Server Platforms</span></h2>
Server Platform | Compatibility
-- | --
| Server Platform | Compatibility |
|---|---|
| Paper | Tested |
| Purpur | Tested |
| Spigot | API compatibility target; not independently verified |Paper | Tested
Purpur | Tested
Spigot | API compatibility target; not independently verified

<div><hr></div><h2><span>Need Help?</span></h2><p><span>If you experience compatibility issues, visit:</span></p><ul><li><p><a href="app://-/Installation"><span>Installation</span></a></p></li><li><p><a href="app://-/Configuration"><span>Configuration</span></a></p></li><li><p><a href="app://-/Troubleshooting"><span>Troubleshooting</span></a></p></li><li><p><a href="https://github.com/aridrochatterjee/Minebridge/issues"><span>GitHub Issues</span></a></p></li></ul><p><em><span>MineBridge — Connecting Minecraft communities with Discord.</span></em></p></body></html># MineBridge Compatibility

MineBridge is designed for Minecraft Java Edition servers running Bukkit-compatible server software.

This page documents the supported platforms, Java requirements, and compatibility information for MineBridge v1.2.0.

---

## 1. Supported Server Platforms

| Server Platform | Compatibility |
|---|---|
| Paper | Tested |
| Purpur | Tested |
| Spigot | API compatibility target; not independently verified |

### Tested Versions

- Paper 26.1.2
- Purpur 1.21.11

Compatibility with other versions may vary depending on Minecraft API changes.

---

## 2. Java Requirements

MineBridge is built using Java 21.

**Recommended environment:**

| Component | Version |
|---|---|
| Java Runtime | Java 21 |
| Build JDK | JDK 21 |
| Build System | Gradle |
| Plugin API | Spigot API 1.20.6 |

Make sure your server is running a compatible Java runtime before installing MineBridge.

---

## 3. Minecraft Edition

MineBridge is designed for:

- Minecraft Java Edition
- Bukkit-compatible server environments

Bedrock players can potentially use MineBridge through a Java server configured with Geyser, but MineBridge itself does not provide Bedrock connectivity.

---

## 4. Dependencies

MineBridge uses the following libraries:

| Dependency | Purpose |
|---|---|
| Spigot API | Minecraft server integration |
| JDA | Discord bot integration |

The plugin JAR includes its required bundled dependencies where applicable.

A separate Discord bot application and bot token are required for Discord integration.

---

## 5. Discord Requirements

To use MineBridge's Discord integration, you need:

- A Discord server.
- A Discord application.
- A configured Discord bot.
- A valid bot token.
- A Discord text channel ID.
- Appropriate bot permissions.

The bot must have the permissions required to send messages and embeds in the configured channels.

---

## 6. Known Limitations

- MineBridge is designed for Minecraft Java Edition servers.
- Discord functionality requires a working internet connection.
- Discord notifications depend on valid bot credentials and channel configuration.
- Compatibility with untested server versions is not guaranteed.
- Third-party plugins or server modifications may affect event behavior.

---

## 7. Compatibility Troubleshooting

### Plugin fails to load

Check:
1. Your server is running a compatible Java version.
2. The MineBridge JAR is placed inside the `plugins` directory.
3. Your server platform supports Bukkit plugins.
4. The server console contains no dependency or loading errors.

### Discord notifications are not working

Check:
1. Your Discord bot token is valid.
2. The bot is online.
3. The configured channel ID is correct.
4. The bot has permission to send messages and embeds.
5. The relevant MineBridge features are enabled.

### Unsupported API or Java errors

Check the server's Java version and ensure you are using a compatible MineBridge release.

---

## 8. Version Information

| Property | Value |
|---|---|
| Plugin | MineBridge |
| Current documented release | 1.2.0 |
| API version | 1.20 |
| Build Java | 21 |
| Build API | Spigot API 1.20.6 |

---

## Need Help?

If you experience compatibility issues, visit:

- [[Installation](app://-/Installation)](Installation)
- [[Configuration](app://-/Configuration)](Configuration)
- [[Troubleshooting](app://-/Troubleshooting)](Troubleshooting)
- [[GitHub Issues](https://github.com/aridrochatterjee/Minebridge/issues)](https://github.com/aridrochatterjee/Minebridge/issues)

*MineBridge — Connecting Minecraft communities with Discord.*