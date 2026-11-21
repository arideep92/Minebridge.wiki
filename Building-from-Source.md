# Building from Source

This guide explains how to compile and package MineBridge v1.3.1 from source code.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Clone the Repository](#1-clone-the-repository)
3. [Compile with Gradle](#2-compile-with-gradle)
4. [Locate the Compiled JAR](#3-locate-the-compiled-jar)
5. [Run the Test Suite](#4-run-the-test-suite)
6. [Install on Your Test Server](#5-install-on-your-test-server)
7. [Troubleshooting Build Issues](#troubleshooting-build-issues)

---

## Prerequisites

Before building MineBridge, verify that you have:
- **Java Development Kit (JDK) 21** or higher installed. Verify with `javac -version`.
- **Git** installed. Verify with `git --version`.
- An active internet connection for downloading Gradle wrapper dependencies.

---

## 1. Clone the Repository

Clone the official MineBridge repository to your local machine:

```bash
git clone https://github.com/aridrochatterjee/Minebridge.git
cd Minebridge
```

---

## 2. Compile with Gradle

MineBridge uses the Gradle Wrapper, so you do not need a separate Gradle installation.

### On Linux or macOS:

```bash
./gradlew build
```

*(If you get a permission error on the wrapper, run `chmod +x gradlew` first).*

### On Windows:

```cmd
gradlew.bat build
```

Gradle will automatically download dependencies, compile all Java source files, run the unit test suites, and generate the shadow JAR containing shaded dependencies (JDA, OkHttp, etc.).

---

## 3. Locate the Compiled JAR

Once the build completes successfully (`BUILD SUCCESSFUL`), find the compiled plugin file in:

```text
build/libs/MineBridge-1.3.1.jar
```

---

## 4. Run the Test Suite

To run all unit tests without packaging the JAR:

```bash
./gradlew test
```

Test reports are generated in HTML format under:
```text
build/reports/tests/test/index.html
```

---

## 5. Install on Your Test Server

1. Stop your Paper, Purpur, or Spigot test server.
2. Copy `build/libs/MineBridge-1.3.1.jar` into your server's `plugins/` directory.
3. Start the server.
4. Verify plugin initialization in the console:
   ```text
   [INFO] [MineBridge] Enabling MineBridge v1.3.1
   ```
5. Run `/mb status` in-game or via console to verify integration health.

---

## Troubleshooting Build Issues

### Build Fails with `Unsupported class file major version`
- Ensure your `JAVA_HOME` environment variable points to a valid JDK 21 installation:
  ```bash
  export JAVA_HOME=/path/to/jdk-21
  ```

### Dependency Download Failures
- Verify that your network or firewall allows outbound HTTPS access to Maven Central and the PaperMC repository.
- Run a clean build:
  ```bash
  ./gradlew clean build --refresh-dependencies
  ```

### Permission Denied on `gradlew`
- Grant execute permissions to the wrapper script:
  ```bash
  chmod +x gradlew
  ```

---

## Related Documentation

- [Developer Guide](Developer-Guide)
- [Contributing Guide](Contributing)
- [Installation Guide](Installation)

---

**MineBridge Documentation**  
Minecraft × Discord Integration  
[GitHub Repository](https://github.com/aridrochatterjee/Minebridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
