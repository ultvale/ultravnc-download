# UltraVNC 1.8.3.2 Download for Windows 10/11 — Remote Access with Plugins

![version](https://img.shields.io/badge/version-1.8.3.2-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-5.2_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

UltraVNC is a VNC fork for Windows that adds things the reference implementation never shipped: screen blanking, an NT service, MS Logon authentication, a mirror driver and a plugin interface for encryption and file transfer. The installer is a single Inno Setup package that can add either the server, the viewer or both, and the service keeps the machine reachable from the lock screen.

The design is modular on purpose. The server captures the screen through a driver — the mirror driver on older systems, a hook DLL on current ones — and hands the frames to an encoder that speaks RFB. Authentication is either the classic VNC password or MS Logon, which checks a Windows account or a domain group. Everything that touches the wire can be wrapped by a DSM plugin, so encryption is an add-on rather than a protocol feature, and both ends must load the same plugin before a session will start.

<p align="center">
  <a href="https://uvnc.eu/download/1800/UltraVNC_1832_x86_Setup.exe">
    <img src="https://img.shields.io/badge/DOWNLOAD-UltraVNC_1.8.3.2-1B5E9B?style=for-the-badge&logo=windows&logoColor=white" alt="Download UltraVNC">
  </a>
</p>

| | |
|---|---|
| **Version** | 1.8.3.2 |
| **Package** | `UltraVNC_1832_x86_Setup.exe` — 5.2 MB |
| **Architecture** | x86 / x64 add-on |
| **Platform** | Windows 10, Windows 11, Windows Server 2016+ |
| **License** | GPLv2 |

## Works with

- Windows 11 (x64)
- Windows 10 21H2 and newer
- Windows Server 2016 / 2019 / 2022
- Windows 7 and 8.1 with the legacy build
- Any standard VNC viewer for the base protocol

## SHA-256 checksum

```
DD35493B09A3C158D1D7DCD5A423C509B0B55610A93358309C757C4B55D592FA  UltraVNC_1832_x86_Setup.exe
```

```powershell
Get-FileHash .\UltraVNC_1832_x86_Setup.exe -Algorithm SHA256
```

Do not run the setup if the string differs from the one printed above.

## Install

1. Run the installer and pick **UltraVNC Server** plus **UltraVNC Viewer** in the component list.
2. Set the VNC password in the server admin properties; MS Logon is configured separately.
3. Allow port 5900 (or the chosen display number) through Windows Firewall.
4. Silent install: `UltraVNC_1832_x86_Setup.exe /VERYSILENT /NORESTART /COMPONENTS="server,viewer"`.

## What it does

- Service mode with MS Logon and Active Directory group checks
- Plugin system for AES encryption, file transfer and screen capture
- Mirror driver plus hooks for faster updates on old GPUs
- Repeater support for machines behind a single public address
- Viewer can send Ctrl-Alt-Del and lock the remote input

## Compatibility

The server is Windows-only, while the viewer also runs under Wine on Linux for occasional use. Base RFB interoperability is good: RealVNC Viewer, TightVNC Viewer and TigerVNC can all open a session against an UltraVNC server, and the UltraVNC viewer can reach their servers. What does not travel is everything built on the plugin bus — an encrypted session needs the DSM plugin on both sides, file transfer needs the UltraVNC file transfer component on both sides, and a mismatch in plugin configuration shows up as a connection that closes right after authentication.

MS Logon is the reason many administrators pick this fork. Instead of a shared password it validates the connecting user against Windows accounts, either a local account or a domain group, and permissions can be split between full control and view-only per user or group. It requires the server to run as a service under an account that can query the local security authority; running the server as a plain application limits it to the simpler password mode.

Ports follow the VNC convention: 5900 for the first display, 5901 for the second, and a Java viewer on 5800 that modern browsers no longer load because the plugin it relies on is gone. Reverse connections use the repeater, where both sides dial out to a third host so neither needs an open inbound port. The mirror driver is only useful up to Windows 7 — on Windows 8 and later the desktop composition path makes it unavailable, and the hook DLL takes over.

## Troubleshooting

**`Failed to connect to server`** — the service is not running, or the firewall drops 5900. Check `uvnc_service` in the service list before touching the viewer settings.

**`Authentication rejected` with MS Logon** — the account is not in the allowed list, or the server cannot resolve the domain. Add the user or group explicitly and confirm the service account can read the domain.

**Session closes immediately after the password prompt** — one side has a DSM plugin loaded and the other does not. Disable the plugin on both ends, or install the same one.

**Screen stays black on Windows 10 or 11** — the mirror driver is not active on current Windows versions. Let the server use the hook DLL, and check that the capture method in the admin properties is not forced to the driver.

**No image at all, but the connection succeeds** — the desktop being captured belongs to another session. Service mode captures the console; a user-mode server only sees its own session.

**Viewer freezes the remote keyboard** — the "lock remote input" option was left on. It can only be released from the viewer that set it, or by restarting the service.

**Installer refuses to register the service** — the setup was not run elevated. Run it as administrator; a per-user install cannot create the service.

## Alternatives

- **TightVNC** — smaller footprint and tighter encoding, without the plugin bus.
- **RealVNC** — commercial, with built-in encryption and cloud connections.
- **TigerVNC** — strong on Linux servers, with a Windows viewer.
- **RustDesk** — self-hostable relay with its own client on both ends.

## FAQ

**Is UltraVNC free?** — Yes, GPLv2. The server, viewer and repeater carry no licence fee.

**Does it work on Windows 11?** — Yes, in service mode with the hook capture path; the mirror driver is a legacy option.

**Is traffic encrypted by default?** — No. Encryption comes from a DSM plugin that has to be installed and enabled on both ends.

**Can it authenticate against Active Directory?** — Yes, through MS Logon, using domain users or groups rather than a shared password.

**How do I reach a machine behind NAT?** — Run a repeater on a public host and configure both the server and the viewer to connect to it in reverse mode.

**Does the Java viewer still work?** — The server still serves it, but current browsers have dropped the plugin it depends on, so it is effectively obsolete.

**Can I run the server without installing it?** — Yes, the server executable can be started directly for a portable session, at the cost of losing service mode and MS Logon.

## Disclaimer

The details above reflect the published 1.8.3.2 build at the time of writing. UltraVNC is distributed under the GNU General Public License version 2, and the name belongs to its authors. This page is an independent index, is not connected to the project, and implies no endorsement.
