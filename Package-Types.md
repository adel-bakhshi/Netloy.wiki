# Package Types

Netloy supports 10 package types across Windows, macOS, and Linux platforms.

---

## Supported Package Types

| Type     | Platform | File Format      | Description                          |
| -------- | -------- | ---------------- | ------------------------------------ |
| EXE      | Windows  | `.exe`           | Inno Setup installer                 |
| MSI      | Windows  | `.msi`           | Windows Installer package            |
| APP      | macOS    | `.app`           | macOS application bundle             |
| DMG      | macOS    | `.dmg`           | macOS disk image                     |
| DEB      | Linux    | `.deb`           | Debian/Ubuntu package                |
| RPM      | Linux    | `.rpm`           | Red Hat/Fedora package               |
| AppImage | Linux    | `.AppImage`      | Portable Linux application           |
| Flatpak  | Linux    | `.flatpak`       | Sandboxed Linux application          |
| Pacman   | Linux    | `.pkg.tar.zst`   | Arch Linux package                   |
| Portable | All      | `.zip`/`.tar.gz` | Compressed archive (no installation) |

---

## Usage

Specify package type with `-t` or `--package-type`:

```
netloy -t exe -r win-x64        # Windows EXE
netloy -t msi -r win-x64        # Windows MSI
netloy -t app -r osx-arm64      # macOS APP
netloy -t dmg -r osx-arm64      # macOS DMG
netloy -t deb -r linux-x64      # Linux DEB
netloy -t rpm -r linux-x64      # Linux RPM
netloy -t appimage -r linux-x64 # Linux AppImage
netloy -t flatpak -r linux-x64  # Linux Flatpak
netloy -t pacman -r linux-x64   # Linux Pacman
netloy -t portable -r linux-x64 # Portable archive
```

---

## When to Use Each Type

### Windows

**EXE (Inno Setup)**

- Standard Windows installer with custom wizard
- Best for consumer applications
- Supports custom branding

**MSI (Windows Installer)**

- Enterprise-ready installer
- Supports Group Policy deployment
- Better for corporate environments

---

### macOS

**APP (Application Bundle)**

- Simple `.app` directory
- Users drag to Applications folder
- No installation wizard

**DMG (Disk Image)**

- Compressed disk image containing `.app`
- Professional distribution format
- Supports code signing and notarization

---

### Linux

**DEB (Debian Package)**

- For Debian, Ubuntu, Linux Mint
- Managed by APT package manager
- Supports dependencies

**RPM (Red Hat Package)**

- For Fedora, RHEL, CentOS, SUSE
- Managed by YUM/DNF package managers
- Enterprise Linux standard

**AppImage (Portable)**

- No installation required
- Runs on most Linux distributions
- Single executable file

**Flatpak (Sandboxed)**

- Sandboxed applications
- Distributed via Flathub
- Cross-distribution compatibility

**Pacman (Arch Linux)**

- For Arch Linux and derivatives
- Must be built on Arch Linux
- Managed by Pacman package manager

---

### Portable

**Portable (Archive)**

- ZIP on Windows, TAR.GZ on Linux/macOS
- No installation needed
- Extract and run
- Must be built on target platform

---

## Quick Selection Guide

Choose based on your target users:

| Your Target             | Recommended Package Types |
| ----------------------- | ------------------------- |
| Windows consumers       | EXE, Portable             |
| Windows enterprise      | MSI, Portable             |
| macOS users             | DMG, Portable             |
| Ubuntu/Debian users     | DEB, AppImage             |
| Fedora/RHEL users       | RPM, AppImage             |
| Arch Linux users        | Pacman, AppImage          |
| All Linux distributions | AppImage, Flatpak         |
| No installation needed  | Portable                  |

---

## See Also

- [Platform-Specific Guides](Platform-Specific-Guides.md) - Detailed build requirements
- [Getting Started](Getting-Started.md) - Quick start guide
- [Configuration Reference](Configuration-Reference.md) - All configuration options
