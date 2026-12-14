<div align="center">
  <img src="assets/SpallOS.jpeg" alt="SpallOS Logo" width="220" />
  <h1>SpallOS</h1>
  <p><strong>A clean, sharp, and grounded custom Linux build.</strong></p>

  <p>
    <a href="#system-overview">
      <img src="https://shields.io" alt="Base" />
    </a>
    <a href="#system-overview">
      <img src="https://shields.io" alt="Desktop" />
    </a>
    <a href="#roadmap">
      <img src="https://shields.io" alt="Status" />
    </a>
    <a href="LICENSE">
      <img src="https://shields.io" alt="License" />
    </a>
  </p>
</div>
---

## About

**SpallOS** is a custom Linux desktop operating system designed to feel cohesive, lightweight, and rock-solid out of the box. Named after *spall*—a clean fragment chipped from a larger stone—SpallOS takes the proven foundation of mainstream Linux and trims away the excess into a focused, opinionated daily driver.

## Core Philosophy

* **Grounded & Reliable:** Built on a battle-tested upstream base so updates don't break your workflow.
* **Clean by Default:** Minimal pre-installed bloat, sensible defaults, and a tailored desktop environment ready from first boot.
* **Modern App Delivery:** Prioritizes containerized and sandboxing-friendly workflows (Flatpak, AppImage, Distrobox) to keep the core system clean.
* **Aesthetic & Functional:** Thoughtfully configured KDE Plasma desktop that balances visual polish with snappy performance.

## System Overview

| Component | Details |
| :--- | :--- |
| **Base System** | Fedora Kinoite / Debian *(Update with final base)* |
| **Desktop Environment** | KDE Plasma (Wayland) |
| **Package Management** | `rpm-ostree` / `apt` + Flatpak |
| **Target Architecture** | `x86_64` |

## Getting Started

> **Note:** SpallOS is currently in active development. Pre-built ISO images will be available on the [Releases](../../releases) page soon.

### Building Locally

```bash
# Clone the repository
git clone https://github.com
cd spallos

# Build instructions coming soon
```

## Roadmap

- [x] Establish project identity and branding
- [ ] Finalize base image configuration
- [ ] Apply custom KDE Plasma theme, defaults, and wallpaper
- [ ] Set up automated ISO / OCI image builds via GitHub Actions
- [ ] Publish initial `v0.1` test release

## Contributing

Feedback, ideas, and pull requests are welcome. Feel free to open an [Issue](../../issues) to report bugs or suggest features.

## License

This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.
