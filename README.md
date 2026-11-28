# SOFTNEX V2RAY SHIELD

A production-grade Windows 10/11 (64-bit) desktop VPN client built with **Python 3.11+**, **PySide6**, and the official **sing-box** core (`v1.14.6`) with **Windows Wintun** full-system TUN mode.

---

## Features

- **Real System-Wide TUN VPN (`sing-box` + `Wintun`)**
  - Routes all Windows IPv4 and IPv6 traffic through `SoftnexTUN`.
  - Enforces DNS-over-tunnel routing (`hijack-dns` + `detour: proxy`) to prevent DNS leaks.
  - Validates every generated configuration with `sing-box check -c` before connecting.
  - Verifies that `sing-box.exe` stays running, Clash API responds, and `SoftnexTUN` adapter is UP with a tunnel IP before displaying **CONNECTED**.
  - Terminates cleanly on disconnect, restores routing, and flushes Windows DNS cache.
  - Prevents duplicate VPN processes and detects Administrator privileges with 1-click UAC elevation.
- **Supported Protocols & Transports**
  - **VLESS** (`tcp`, `ws`, `grpc`, `http`/`h2`, `httpupgrade`, `xtls-rprx-vision`, TLS, uTLS, REALITY)
  - **VMess** (`v2rayN` Base64 JSON and URI format, `tcp`, `ws`, `grpc`, `http`/`h2`, `httpupgrade`, TLS)
  - **Trojan** (`tcp`, `ws`, `grpc`, `http`/`h2`, `httpupgrade`, TLS, REALITY)
  - **Shadowsocks** (SIP002 & legacy Base64, AEAD & 2022 ciphers)
  - Strict validation: unsupported transports, TLS modes, plugins, or unrecognized parameters are explicitly reported—never silently discarded.
- **Profile & QR Management**
  - Import single or batch share links via paste/clipboard.
  - Import from QR code image files or scan QR codes directly from your screen.
  - Rename, delete, select active profile, and test server TCP/TLS connectivity latency.
- **Security**
  - Server profiles (UUIDs, passwords, Reality keys) are encrypted at rest with **Windows DPAPI** (`CryptProtectData`).
  - Automatic secret redaction in both dashboard/log viewer and `sing-box` output streams.
  - SHA-256 verification of bundled `sing-box.exe` and `wintun.dll` before execution.
- **Modern Dark Desktop UI**
  - Dark navy (`#040814`), electric blue (`#287BFF`), cyan (`#00E5FF`), animated shield connect button, live throughput sparkline, system tray integration, themes, and multi-language UI (`en`, `es`, `de`, `zh`).

---

## Project Architecture

```text
softnex-v2ray-shield/
├── main.py                     # Single-instance launcher & Qt application entry point
├── requirements.txt            # Python dependencies
├── pytest.ini                  # Pytest configuration
├── assets/                     # Custom SVG/PNG logo, multi-size Windows .ico, generator
├── runtime/                    # Official sing-box.exe (v1.14.6) & wintun.dll (v0.14.1)
├── config/                     # Constants, i18n translations, theme QSS, sample profiles
├── models/                     # ServerProfile, AppSettings, TrafficStats, ConnectionState
├── core/                       # Share-link parser, sing-box JSON generator, DPAPI & redactor
├── services/                   # VPNEngine, StorageService, QR service, network/startup services
├── ui/                         # PySide6 Dashboard, Profiles/Import, Logs, Settings, custom widgets
├── tests/                      # Automated pytest suite
└── installer/                  # PyInstaller .spec, Inno Setup .iss, and build_exe.ps1
```

---

## Running from Source

1. **Prerequisites**: Windows 10/11 (64-bit), Python 3.11–3.13 (64-bit).
2. **Create a virtual environment & install dependencies**:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\pip.exe install -r requirements.txt
   ```
3. **Verify official runtime binaries** are present in `runtime/`:
   - `runtime\sing-box.exe` (`v1.14.6` windows-amd64)
   - `runtime\wintun.dll` (`v0.14.1` amd64)
4. **Run automated tests**:
   ```powershell
   .\.venv\Scripts\python.exe -m pytest -v
   ```
5. **Launch the application**:
   ```powershell
   .\.venv\Scripts\python.exe main.py
   ```
   > **Note on TUN Mode**: Creating the `SoftnexTUN` Wintun adapter requires **Administrator privileges**. You can launch directly from an elevated terminal or click **Relaunch as Admin** inside the app when prompted.

---

## Building the Windows EXE & Distributable Installer

1. **Install Inno Setup 6** (optional, required to compile the `.exe` setup wizard):
   ```powershell
   winget install JRSoftware.InnoSetup
   ```
2. **Run the build script**:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\installer\build_exe.ps1
   ```
3. **Build outputs**:
   - Portable application folder & executable: `dist\SoftnexV2RayShield\SoftnexV2RayShield.exe`
   - Distributable Windows installer: `dist\installer\SoftnexV2RayShield-Setup-1.0.0.exe`

---

## Sample Profiles

See [config/sample_profiles.txt](config/sample_profiles.txt) for valid VLESS Reality, VMess WebSocket TLS, Trojan gRPC, and Shadowsocks test links (replace placeholder addresses/UUIDs with your own server details before connecting).

