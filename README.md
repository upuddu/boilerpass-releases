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

Every installer includes the VPN client and helper. Your computer may ask for administrator approval.

- On macOS, drag BoilerPass to Applications. Use macOS 14 or later on Intel and 15 or later on Apple silicon for full VPN support.
- On Windows, choose Setup or the MSI package. Both include the offline WebView2 installer and install it automatically if needed.
- On Linux, VPN requires systemd and the `ip` command (iproute2). Open the DEB or RPM in your software center to install dependencies automatically. This may require internet access.
- The portable Linux AppImage includes GTK and WebKitGTK. Allow it to run as a program in its file properties. Installing or updating the VPN helper uses your desktop’s administrator prompt (polkit and `pkexec`). If that prompt or the `ip` command is missing, choose DEB or RPM.

macOS builds are signed and notarized. Windows installers have updater signatures but lack
Authenticode signatures, so SmartScreen may show a warning. Verify the download source before opening.

## First sign-in

Follow the in-app guide to open Microsoft Security info in your browser. You approve sign-in and
confirm enrollment yourself. Keep a second approved sign-in method in case you lose your computer.
BoilerPass keeps saved credentials in the system keychain. If it’s unavailable, they last only until
you quit. BoilerPass keeps credentials off the jump host.

The app prefers hybrid post-quantum key exchange for SSH and its own HTTPS requests when supported.
Each connection negotiates separately. Older servers may use classical encryption. Your browser
and the OpenConnect VPN tunnel use their own security settings.

This independent project is unaffiliated with Purdue University. This repository distributes installers only.
