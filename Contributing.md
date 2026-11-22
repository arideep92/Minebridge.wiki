# Contributing to MineBridge

Thank you for your interest in contributing to MineBridge! We welcome bug fixes, documentation improvements, feature additions, and performance enhancements.

---

## Table of Contents

1. [How to Contribute](#how-to-contribute)
2. [Development Environment](#development-environment)
3. [Coding Standards](#coding-standards)
4. [Testing Requirements](#testing-requirements)
5. [Submitting Pull Requests](#submitting-pull-requests)
6. [Reporting Bugs & Suggestions](#reporting-bugs--suggestions)

---

## How to Contribute

1. Fork the [MineBridge GitHub repository](https://github.com/aridrochatterjee/MineBridge).
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/MineBridge.git
   cd MineBridge
   ```
3. Create a feature or bugfix branch:
   ```bash
   git checkout -b feature/my-new-feature
   ```
4. Implement your changes following our coding standards.
5. Run the test suite and verify the build passes.
6. Commit your changes with clear, concise commit messages.
7. Push your branch to GitHub and submit a Pull Request.

---

## Development Environment

- **JDK 21** or higher
- **Git**
- **Gradle** (or use the included `./gradlew`)
- An IDE such as IntelliJ IDEA, Eclipse, or VS Code

---

## Coding Standards

- **Java Version**: Write idiomatic Java 21. Use records, pattern matching, and streams where they improve readability.
- **Defensive Integrations**: Optional dependencies (LuckPerms, Vault, EssentialsX, Multiverse-Core, PlaceholderAPI) must never be hard-coded or required. Any interaction with third-party APIs must be trapped and degrade cleanly.
- **Thread Safety**: Never perform blocking I/O or HTTP requests on the Minecraft server primary thread. Use asynchronous tasks or background worker threads.
- **Security & Privacy**:
  - Never commit bot tokens, webhook secrets, or private server credentials.
  - Never allow raw user chat to be interpolated into placeholder engines or template formatters without sanitization.
  - Raw `§` section signs from Discord must be stripped to prevent unauthorized formatting injection in Minecraft.
- **Code Style**: Follow standard Java naming conventions and maintain consistent indentation (4 spaces).

---

## Testing Requirements

Before opening a Pull Request, verify that all unit tests pass and the build succeeds:

```bash
./gradlew test
./gradlew shadowJar
```

When introducing new features, commands, or classifiers, add corresponding unit tests under `src/test/java/`.

---

## Submitting Pull Requests

When creating a Pull Request:
- Provide a clear description of the problem being solved or the feature being added.
- Reference any related issue numbers (e.g., `Fixes #12`).
- Include test results or instructions for verifying the change on a live server.
- Keep pull requests focused on a single change or feature.

---

## Reporting Bugs & Suggestions

### Found a Bug?
Open an issue on the [MineBridge GitHub Issues page](https://github.com/aridrochatterjee/MineBridge/issues). Please include:
- MineBridge version (`/version MineBridge`)
- Minecraft server platform and version (e.g. Paper 1.20.6 build 148)
- Java runtime version (`java -version`)
- Console logs or stack traces (scrubbed of any bot tokens or webhook URLs)
- Steps to reproduce the issue

### Have a Feature Idea?
Open a feature request on [GitHub Issues](https://github.com/aridrochatterjee/MineBridge/issues) describing:
- The proposed functionality
- The problem it solves or workflow it improves
- Suggested configuration options or command interface

---

## Related Documentation

- [Developer Guide](Developer-Guide)
- [Building from Source](Building-from-Source)
- [GitHub Repository](https://github.com/aridrochatterjee/MineBridge)

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/aridrochatterjee/MineBridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
