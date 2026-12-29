# Nexway Desktop

Official release distribution repository for **Nexway Desktop** (`Nexway`) — a cross-platform native desktop app and bundled zero-Node `nexway` CLI for managing local HTTP(S) tunnels, endpoints, and live traffic logs.

- **Website & Download Center:** https://nexway.space/download
- **Cloud Console:** https://app.nexway.space
- **Documentation:** https://nexway.space/docs
- **Standalone CLI (npm):** https://github.com/nexwayspace/cli

---

## Downloads (Latest Release)

Visit the [Latest Release](https://github.com/nexwayspace/desktop/releases/latest) or download directly:

### macOS (12 Monterey+)
| Architecture | Format | Direct Download |
| --- | --- | --- |
| Apple Silicon (M1–M4) | `.dmg` | [Download Apple Silicon (.dmg)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-mac-arm64.dmg) |
| Intel (x64) | `.dmg` | [Download Intel (.dmg)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-mac-x64.dmg) |
| Apple Silicon (M1–M4) | `.zip` | [Download Apple Silicon (.zip)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-mac-arm64.zip) |
| Intel (x64) | `.zip` | [Download Intel (.zip)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-mac-x64.zip) |

### Windows (10 / 11)
| Architecture | Format | Direct Download |
| --- | --- | --- |
| 64-bit (x64) | NSIS Installer (`.exe`) | [Download Windows x64 (.exe)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-win-x64.exe) |
| ARM64 | NSIS Installer (`.exe`) | [Download Windows ARM64 (.exe)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-win-arm64.exe) |
| 64-bit (x64) | Portable (`.exe`) | [Download Portable (.exe)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-win-x64-portable.exe) |

### Linux (Ubuntu, Debian, Fedora, Arch)
| Distribution / Arch | Format | Direct Download |
| --- | --- | --- |
| Universal (x64) | `.AppImage` | [Download AppImage (x64)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-linux-x86_64.AppImage) |
| Ubuntu / Debian (x64) | `.deb` | [Download .deb (amd64)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-linux-amd64.deb) |
| Universal (ARM64) | `.AppImage` | [Download AppImage (arm64)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-linux-arm64.AppImage) |
| Ubuntu / Debian (ARM64) | `.deb` | [Download .deb (arm64)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-linux-arm64.deb) |
| Archive (x64 / ARM64) | `.tar.gz` | [x64 (.tar.gz)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-linux-x64.tar.gz) · [arm64 (.tar.gz)](https://github.com/nexwayspace/desktop/releases/latest/download/Nexway-1.0.1-linux-arm64.tar.gz) |

---

## Features

- **Applications, Tunnels & Endpoints**: Save localhost presets (`localhost:<port>`) and Start, Pause, Resume, Stop, or Restart encrypted HTTPS tunnels in one click.
- **Private Password-Protected Tunnels**: Reveal, copy, and rotate access passwords directly from the app card (Pro & Pay-as-you-go).
- **Browser Client Auth & OS Keychain**: Sign in via Google, GitHub, Passkeys, 2FA, or Access Token (`nxd_` / `nxp_` / `nxe_`) — shared automatically with the `nexway` CLI.
- **Bundled Zero-Node CLI**: Auto-installs `nexway` on PATH powered by Electron's built-in runtime (no separate Node.js installation required).
- **Live Incoming & Outgoing Traffic Logs**: Inspect HTTP requests, response sizes (`↓`/`↑`), latencies, and `frpc` engine logs right inside the app.

---

## Verifying Downloads

Every release includes a [`SHA256SUMS.txt`](https://github.com/nexwayspace/desktop/releases/latest/download/SHA256SUMS.txt) file:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

---

## Support & Security

- Support: support@nexway.space
- Security disclosures: security@nexway.space
