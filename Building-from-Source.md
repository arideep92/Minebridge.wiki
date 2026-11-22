# Building from Source

This guide explains how to compile and package MineBridge v1.4.0 from source code.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1 — Clone the Repository](#step-1--clone-the-repository)
3. [Step 2 — Compile with Gradle](#step-2--compile-with-gradle)
4. [Step 3 — Locate the Compiled JAR](#step-3--locate-the-compiled-jar)
5. [Step 4 — Run the Test Suite](#step-4--run-the-test-suite)
6. [Step 5 — Install on Your Test Server](#step-5--install-on-your-test-server)
7. [Troubleshooting Build Issues](#troubleshooting-build-issues)

---

## Prerequisites

Before building MineBridge, verify that you have:
- **Java Development Kit (JDK) 21** or higher installed. Verify with `javac -version`.
- **Git** installed. Verify with `git --version`.
- An active internet connection for downloading Gradle wrapper dependencies.

---

## Step 1 — Clone the Repository

Clone the official MineBridge repository to your local machine:

```bash
git clone https://github.com/aridrochatterjee/MineBridge.git
cd MineBridge
```

---

## Step 2 — Compile with Gradle

MineBridge uses the Gradle Wrapper, so you do not need a separate Gradle installation.

### On Linux or macOS:

```bash
./gradlew shadowJar
```
*(If you get a permission error on the wrapper, run `chmod +x gradlew` first).*

### On Windows:

```cmd
gradlew.bat shadowJar
```

Gradle will automatically download dependencies, compile all Java source files, run unit test suites, and generate the shaded JAR containing relocated dependencies (JDA, OkHttp, Jackson, etc.).

---

## Step 3 — Locate the Compiled JAR

Once the build completes successfully (`BUILD SUCCESSFUL`), find the compiled plugin file in:

```text
build/libs/MineBridge-1.4.0.jar
```

---

## Step 4 — Run the Test Suite

To run all unit tests without packaging the JAR:

```bash
./gradlew test
```

Test reports are generated in HTML format under:
```text
build/reports/tests/test/index.html
```

---

## Step 5 — Install on Your Test Server

1. Stop your Paper, Purpur, or Spigot test server.
2. Copy `build/libs/MineBridge-1.4.0.jar` into your server's `plugins/` directory.
3. Start the server.
4. Verify plugin initialization in the console:
   ```text
   [INFO] [MineBridge] Enabling MineBridge v1.4.0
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
- Verify that your network or firewall allows outbound HTTPS access to Maven Central and the SpigotMC repository.
- Run a clean build:
  ```bash
  ./gradlew clean shadowJar --refresh-dependencies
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
[GitHub Repository](https://github.com/aridrochatterjee/MineBridge) · [Modrinth](https://modrinth.com/plugin/minebridge)
