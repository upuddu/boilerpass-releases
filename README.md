# BoilerPass

Purdue VPN, SSH, file transfers, remote desktops, printing and verification codes in one desktop app.

[Download BoilerPass](https://boilerpass.umbertopuddu.com/download) · [All releases](https://github.com/upuddu/boilerpass-releases/releases)

## Choose your installer

| Platform | x64 | ARM64 |
|---|---|---|
| macOS | Intel `_x64.dmg` | Apple silicon `_aarch64.dmg` |
| Windows | `_x64-setup.exe` | `_arm64-setup.exe` |
| Debian / Ubuntu | `_amd64.deb` | `_arm64.deb` |
| Fedora / RHEL | `.x86_64.rpm` | `.aarch64.rpm` |
| Other supported Linux distributions | `_amd64.AppImage` | `_aarch64.AppImage` |

Windows MSI installers are also available. The VPN client is bundled. Linux requires WebKitGTK 4.1.
macOS builds are signed and notarized. Windows installers have updater signatures but lack
Authenticode signatures, so SmartScreen may show a warning. Verify the download source before opening.

## First sign-in

Follow the in-app guide to open Microsoft Security info in your browser. You approve sign-in and
confirm enrollment yourself. Keep a second approved sign-in method in case you lose your computer.
BoilerPass stores saved credentials in the OS keychain. It does not back them up on a jump host.

The app prefers hybrid post-quantum key exchange for SSH and its own HTTPS requests when supported.
Each connection negotiates separately. Older servers may use classical encryption. Your browser
and the OpenConnect VPN tunnel use their own security settings.

This independent project is unaffiliated with Purdue University. This repository distributes installers only.
