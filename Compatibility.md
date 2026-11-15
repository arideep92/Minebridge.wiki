# MineBridge Compatibility

MineBridge is designed for **Minecraft Java Edition** servers running Bukkit-compatible server software.

This page documents supported server platforms, Java requirements, API compatibility, and testing information for **MineBridge v1.2.0**.

## 1. Supported Server Platforms

| Server Platform | Compatibility | Status |
|---|---|---|
| Paper | Supported | Tested |
| Purpur | Supported | Tested |
| Spigot | API-compatible target | Not independently verified |

## 2. Java Requirements

| Component | Requirement |
|---|---|
| Java Runtime | Java 21 |
| Minecraft Edition | Java Edition |
| Plugin API | Bukkit / Spigot API |
| Plugin Version | 1.2.0 |

Make sure your server is running a compatible Java runtime before installing MineBridge.

## 3. Compatibility Notes

- MineBridge uses the Bukkit-compatible plugin architecture.
- Paper and Purpur are supported platforms.
- Spigot is an API-compatible target but has not been independently verified.
- Some features may behave differently depending on server implementation and version.
- Discord integration requires a valid Discord bot application and bot token.

## 4. Tested Environment

| Environment | Result |
|---|---|
| Paper | Tested |
| Purpur | Tested |
| Discord Integration | Tested |
| Chat Synchronization | Tested |
| Player Event Notifications | Tested |
| Death Notifications | Tested |
| Advancement Notifications | Tested |

## 5. Reporting Compatibility Issues

If you encounter compatibility problems, please provide:

1. Minecraft server version.
2. Server software (Paper, Purpur, or Spigot).
3. Java version.
4. MineBridge version.
5. Relevant console errors or stack traces.

Report issues through [GitHub Issues](https://github.com/aridrochatterjee/Minebridge/issues).

## Need Help?

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Features](Features)
- [Commands & Permissions](Commands-and-Permissions)
- [GitHub Repository](https://github.com/aridrochatterjee/Minebridge)

---

*MineBridge — Connecting Minecraft communities with Discord.*