# Contributing to NeoTuinity

Thank you for your interest in contributing to **NeoTuinity**! Because NeoTuinity is a multi-version NeoForge server optimization fork targeting **Minecraft 26.1.x, 26.2, 26.3, and 26.4.x**, keeping patches clean, modular, and version-safe is essential.

---

## 📋 Table of Contents
1. [Prerequisites & Environment](#prerequisites--environment)
2. [Repository Setup](#repository-setup)
3. [Multi-Version Guidelines](#multi-version-guidelines)
4. [Mixin & Code Standards](#mixin--code-standards)
5. [Testing Checklist](#testing-checklist)
6. [Pull Request Process](#pull-request-process)

---

## 🛠️ Prerequisites & Environment

Before you start developing, ensure your environment matches the project requirements:
* **JDK:** Java 21 (Eclipse Temurin or GraalVM recommended)
* **IDE (Choose One):**
  * **IntelliJ IDEA:** Install the **Minecraft Development** plugin for Mixin and Access Transformer support.
  * **Visual Studio Code(Free Alternative, Great for pepole that ran out of money):** Install the **Extension Pack for Java** (`vscjava.vscode-java-pack`) and **Gradle for Java** (`vscjava.vscode-gradle`) extensions.
* **Git:** Configured with LF (`input`) line endings

---

## 🚀 Repository Setup

1. **Fork & Clone** the repository:
   ```bash
   git clone https://github.com<your-username>/NeoTuinity.git
   cd NeoTuinity
   ```
2. **Generate IDE Run Configurations:**
   * **IntelliJ IDEA:**
     ```bash
     ./gradlew genIntellijRuns
     ```
   * **Visual Studio Code:**
     ```bash
     ./gradlew genVSCodeRuns
     ```
3. **Build All Target Versions** (`26.1.x`, `26.2`, `26.3`, `26.4.x`) to verify your setup:
   ```bash
   ./gradlew build
   ```

---

## 🔀 Multi-Version Guidelines

NeoTuinity maintains parity across **26.1.x, 26.2, 26.3, and 26.4.x** from a shared codebase:
* **Avoid Duplicate Logic:** Keep shared optimizations in the common source set whenever possible.
* **Version Guards:** Use Stonecutter / preprocessor comments (e.g., `//? if >=26.4 { ... //? }`) strictly for API differences such as `HolderLookup.Provider` registry changes or `GuiGraphicsExtractor` updates in `26.4.x`.
* **Cross-Version Verification:** Any bug fix or optimization submitted for one `26.x` version must be verified to compile across **all four** supported target versions before opening a PR.

---

## 🧩 Mixin & Code Standards

Because NeoTuinity modifies core server internals (chunk sending, entity tracking, Netty packet handling), follow these strict rules:
* **Preserve Vanilla Parity:** Optimizations must not break vanilla redstone, mob spawning, or entity collision mechanics.
* **Non-Destructive Mixins:** Prefer `@Inject`, `@WrapOperation`, and `@ModifyExpressionValue` (via MixinExtras) over `@Overwrite`. Document any unavoidable `@Overwrite` with a clear explanation.
* **Access Transformers:** Place all visibility and mutability changes in `src/main/resources/META-INF/accesstransformer.cfg` instead of using invasive Mixin accessors where possible.
* **Mod Compatibility:** Guard optional mod integrations (such as Radium or FerriteCore) using `ModList.get().isLoaded("<modid>")` and toggleable mixin plugins.
* **Licensing:** Retain original MIT license headers from upstream **RelativityMC / VMP-fabric** on all ported files.

---

## 🧪 Testing Checklist

Before submitting a Pull Request, please verify:
- [ ] All target versions (`26.1.x`, `26.2`, `26.3`, `26.4.x`) compile cleanly with `./gradlew build`.
- [ ] Dedicated server boots cleanly without Mixin application warnings or crashes.
- [ ] Tested alongside **Radium** and **FerriteCore** to confirm no Mixin conflicts occur.
- [ ] Chunk loading and entity tracking behave normally with multiple concurrent player connections.

---

## 📬 Pull Request Process

1. Create a feature or fix branch from `main` (e.g., `fix/26.4-chunk-packet-leak` or `feat/entity-tracker-cache`).
2. Keep commits atomic and descriptive.
3. Open a Pull Request against `main` and include:
   * A summary of the performance improvement or bug fix.
   * Benchmark results (MSPT / TPS or heap usage comparisons via Spark) if submitting a performance optimization.
   * Confirmation of which Minecraft `26.x` versions were runtime-tested.

---

## 🧪 Testing Checklist

Before submitting a Pull Request, please verify:
- [ ] All target versions (`26.1.x`, `26.2`, `26.3`, `26.4.x`) compile cleanly with `./gradlew build`.
- [ ] Dedicated server boots cleanly without Mixin application warnings or crashes.
- [ ] Tested alongside **Radium** and **FerriteCore** to confirm no Mixin conflicts occur.
- [ ] Chunk loading and entity tracking behave normally with multiple concurrent player connections.

---

## 📬 Pull Request Process

1. Create a feature or fix branch from `main` (e.g., `fix/26.4-chunk-packet-leak` or `feat/entity-tracker-cache`).
2. Keep commits atomic and descriptive.
3. Open a Pull Request against `main` and include:
   * A summary of the performance improvement or bug fix.
   * Benchmark results (MSPT / TPS or heap usage comparisons via Spark) if submitting a performance optimization.
   * Confirmation of which Minecraft `26.x` versions were runtime-tested.
