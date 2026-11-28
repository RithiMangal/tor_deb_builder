# 🛡️ Tor .deb Builder & System Integration Suite

[![Rust](https://img.shields.io/badge/Rust-0.31-%23000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![egui](https://img.shields.io/badge/GUI-egui%20%2F%20eframe-blueviolet?style=for-the-badge)](https://github.com/emilk/egui)
[![Tor](https://img.shields.io/badge/Tor-0.4.9.17-7e469b?style=for-the-badge&logo=tor&logoColor=white)](https://www.torproject.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

• Strategic Recommendation: Frames Lubuntu as the primary native development environment for guaranteed stability.
• Technical Breakdown: Bullet points highlighting the streamlined configuration, low resource footprint, and its ability to revive older hardware with zero lag.
• Veteran Insight: Concludes with an engaging nod to the fun of managing multiple Linux environments.

A commercial-grade, zero-dependency portable Rust desktop application built for high-security environments. It compiles custom Tor `.deb` packages from source, strips debug symbols for minimal binary footprint, handles smart in-place upgrades (`Replaces: tor`, `Provides: tor`), and integrates seamlessly with **AnonSurf 5.0** and **Vanguards 0.3.1** onion-routing guard protections.

---

## ⚡ Architectural Highlights

- **Portable Rust GUI (`egui`/`eframe`)**: Custom-rendered dark neon luminous UI with vector window controls (Min/Max/Close), metallic gradient buttons, interactive hover glow effects, and a custom draggable top bar. Delivered as a standalone AppImage.
- **Robust Build Pipeline**: Stages `make DESTDIR=... install` without blocking sudo prompts, automatically strips ELF binaries (`/usr/bin/tor` reduced to ~3.5 MB), and generates clean Debian metadata (`control`, `postinst`, bundled hardened `tor.service`).
- **Smart Force-Overwrite Installation**: Invokes `pkexec dpkg -i --force-overwrite` to bypass `tor-geoipdb` file conflicts while seamlessly preserving system integrity.
- **Automated Service Orchestration**: Automatically re-initializes and restarts Tor, Anonsurf daemon (`anonsurfd`), and Vanguards upon successful package installation.
- **Security Hardening**:
  - `CAP_NET_BIND_SERVICE` capability assigned directly via `setcap` and systemd `AmbientCapabilities`.
  - Non-privileged execution under the dedicated `debian-tor` user.
  - Strict ControlPort `9051` authentication cookie permissions (`chmod 644`) and secure `DataDirectory` fencing (`mode 700`).

---

## 🚀 Quick Start Guide

### 1. Build from Source or Run the AppImage
```bash
# Clone repository
git clone https://github.com/RithiMangal/tor_deb_builder.git
cd tor_deb_builder

# Build release binary
cargo build --release

# Or launch the standalone AppImage
./tor_deb_builder-x86_64.AppImage
```

### 2. Workflow Operation
1. **Browse & Select Tor Source**: Point the app to your extracted Tor source directory (containing `./configure`).
2. **Create .deb**: Click **Create .deb** to execute compilation, binary stripping, and packaging in real time with live streaming build logs.
3. **Move & Install**: Choose whether to relocate the resulting `.deb` package via the built-in modal picker, then click **Install .deb** to deploy system-wide.
4. **Release Notes**: Generate comprehensive GitHub-release-ready `RELEASE_NOTES.md` files complete with SHA256 cryptographic checksums and security attestations.

---

## 🛠️ System Requirements

- **OS**: Linux (Ubuntu 22.04+ / Debian 12+)
- **Build Dependencies**: `build-essential`, `libevent-dev`, `libssl-dev`, `zlib1g-dev`, `pkg-config`
- **Privilege Escalation**: `pkexec` (PolicyKit) for authorized package installation

---

## 📦 Verified Service Stack

| Component | Version | Role |
|---|---|---|
| **Tor** | `0.4.9.17` | Core onion-routing overlay network daemon |
| **AnonSurf** | `5.0` | System-wide transparent proxy & DNS leak protection (`anonsurfd`) |
| **Vanguards** | `0.3.1` | Advanced layer-2/layer-3 guard node protection against side-channel attacks |
| **OnionShare** | `2.6.3-3` | Secure, anonymous ephemeral file sharing via v3 hidden services |

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.
