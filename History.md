# Project History: Tuinity & NeoTuinity

## Part 1: Original Tuinity (2019 – 2021)

### Origins & Purpose (2019 – 2020)
Created by **Spottedleaf**, **Tuinity** began as a high-performance downstream fork of **Paper** (PaperMC). Its primary goal was to significantly improve server-side tick performance and scalability for high-player-count Minecraft servers without altering core vanilla gameplay mechanics.

### Key Technical Innovations
During its active development, Tuinity pioneered several major optimizations that became foundational to modern Minecraft server software:
* **No-Tick View Distance:** Decoupled chunk loading/sending from entity and block ticking, allowing servers to render distant terrain for players without causing tick lag.
* **Chunk System & Entity Tracking Rewrites:** Overhauled chunk loading pipelines and entity tracking logic to eliminate main-thread bottlenecks on busy servers.
* **Starlight Integration:** Introduced a ground-up rewrite of Minecraft's light engine, drastically speeding up chunk generation and lighting updates.

### Upstream Merge & Archival (September 2021)
In 2021, Spottedleaf joined the core **PaperMC** development team and began merging Tuinity's performance patches directly into Paper itself. Because maintaining a separate fork was no longer necessary once Paper absorbed its features, Spottedleaf officially **archived the Tuinity repository on September 12, 2021**, ending official development at **Minecraft 1.17.1**.

---

## Part 2: NeoTuinity Revival (2026 – Present)

### Fork Creation & Initial Cleanup (November 15, 2026)
After more than five years of archival, I forked the original `Tuinity/Tuinity` codebase to launch **NeoTuinity**, aiming to modernize the project's build environment, documentation, and version support. My initial commits focused on adding method parameter documentation and restructuring repository files.

### CI/CD & Modern Java Migration (November 17 – 20, 2026)
To bring the legacy 2021 build pipeline up to modern standards, I completely refactored the GitHub Actions workflows:
* Upgraded the build toolchain from legacy **JDK 16** to support modern Java environments (**JDK 17, 21, and 27**).
* Replaced outdated Paperclip archiving workflows with a streamlined continuous integration (CI) build job.

### Rebranding & Contributor Setup (November 20 – 28, 2026)
With the build pipeline updated, I refreshed the repository's documentation and branding:
* Updated project branding assets (`tuinity-logo.webp`) and rewrote `README.md` to establish **NeoTuinity** as a modern continuation while explicitly crediting Spottedleaf's original work.
* Structured `CONTRIBUTING.md` with clear development task checklists to organize ongoing modernization efforts.

### Historical Documentation & Version Roadmap (December 5, 2026)
* Added formal historical documentation (`History.md`) linking Spottedleaf's original 2019–2021 Tuinity timeline with NeoTuinity's updated Minecraft version roadmap.
* Updated GitHub issue templates to support modern bug reporting and feature tracking.
* Added a formal security policy (`SECURITY.md`) outlining vulnerability reporting guidelines and supported versions.



