# Platform-Specific Guides

Netloy supports building packages for multiple platforms. This guide provides an overview of each package type, required files, and platform-specific considerations.

## Quick Reference

| Package Type                   | Platform | Build OS        | Required Files             | External Tools           |
| ------------------------------ | -------- | --------------- | -------------------------- | ------------------------ |
| [EXE](#windows-exe)            | Windows  | Windows only    | `.ico` icon                | Inno Setup               |
| [MSI](#windows-msi)            | Windows  | Windows only    | `.ico` icon                | WiX v3 (auto-downloaded) |
| [APP](#macos-app)              | macOS    | macOS only      | `Info.plist`, `.icns` icon | Built-in tools           |
| [DMG](#macos-dmg)              | macOS    | macOS only      | `Info.plist`, `.icns` icon | Built-in tools           |
| [DEB](#linux-deb)              | Linux    | Linux only      | `.desktop`, `.svg` icon    | dpkg-deb                 |
| [RPM](#linux-rpm)              | Linux    | Linux only      | `.desktop`, `.svg` icon    | rpmbuild                 |
| [AppImage](#linux-appimage)    | Linux    | Linux only      | `.desktop`, `.svg` icon    | appimagetool             |
| [Flatpak](#linux-flatpak)      | Linux    | Linux only      | `.desktop`, `.svg` icon    | flatpak-builder          |
| [Pacman](#linux-pacman)        | Linux    | Arch Linux only | `.desktop`, `.svg` icon    | makepkg                  |
| [Portable](#portable-archives) | Any      | Same as target  | Icons for target           | Built-in tools           |

---

## Platform Build Requirements

### Windows Packages (EXE, MSI)

**Build OS:** Windows only

You **cannot** build Windows installers on Linux or macOS. Cross-compilation is not supported for installer formats.

**Required files:**

- `.ico` icon file (Windows icon format)

**Optional files:**

- `ExeWizardImageFile` - Setup wizard image (`.bmp`, 164×314 pixels)
- `ExeWizardSmallImageFile` - Setup wizard header (`.bmp`, 55×58 pixels)
- `SetupUninstallScript` - Custom uninstall script (`.bat`)

**External tools:**

- **EXE:** [Inno Setup](https://jrsoftware.org/isinfo.php) - Must be installed manually
- **MSI:** WiX Toolset v3 - **Automatically downloaded** by Netloy

---

### macOS Packages (APP, DMG)

**Build OS:** macOS only

You **cannot** build macOS application bundles on Windows or Linux. Apple's code signing and notarization tools are macOS-exclusive.

**Required files:**

- `MacOsInfoPlist` - Application metadata file path
- `.icns` icon file (macOS icon format)

**Optional files:**

- `MacOsEntitlements` - Security permissions file (recommended for code signing)

**Configuration file options:**

```
MacOsInfoPlist = ./Deploy/Info.plist
MacOsEntitlements = ./Deploy/MyApp.entitlements
```

**External tools:**

- All tools are **built-in** to macOS (codesign, hdiutil, productbuild)

**Code signing and notarization (via command-line arguments):**

```
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application: Your Name (TEAM_ID)" \
  --apple-id "your@email.com" \
  --apple-team-id "TEAM_ID" \
  --apple-password "app-specific-password"
```

**Important:** Code signing options (`--signing-identity`, `--apple-id`, `--apple-team-id`, `--apple-password`) are **command-line arguments only**, not configuration file properties.

## macOS Code Signing and Notarization (Optional)

Code signing and notarization for macOS APP and DMG packages are **completely optional**. Netloy will only perform signing and notarization if you provide the required command-line arguments.

### When Signing/Notarization Happens

Netloy performs code signing and notarization **only if ALL required arguments are provided**:

**For Code Signing Only:**

- `--signing-identity` - Your Developer ID Application certificate

**For Full Notarization (requires all four):**

- `--signing-identity` - Your Developer ID Application certificate
- `--apple-id` - Your Apple ID email
- `--apple-team-id` - Your 10-character Team ID
- `--apple-password` - App-specific password

### Build Scenarios

#### Scenario 1: No Signing (Development Build)

Build without any signing arguments - package will not be signed or notarized.

```
# Simple build - no signing
netloy -t app -r osx-arm64

# DMG without signing
netloy -t dmg -r osx-x64
```

**Result:** Unsigned `.app` or `.dmg` file suitable for:

- Personal use
- Development and testing
- Internal distribution where Gatekeeper can be bypassed

**Warning:** Users will see "unidentified developer" warning on first launch.

---

#### Scenario 2: Code Signing Only

Provide only `--signing-identity` to sign the package without notarization.

```
# Sign APP bundle
netloy -t app -r osx-arm64 \
  --signing-identity "Developer ID Application: Your Name (TEAM_ID)"

# Sign DMG
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application"
```

**Result:** Signed package that:

- Validates code integrity
- Shows your developer name in macOS dialogs
- Still shows Gatekeeper warning (not notarized)

**Use case:** Testing signed builds before notarization.

---

#### Scenario 3: Full Signing and Notarization

Provide all four arguments to sign and notarize the package.

```
# Sign and notarize APP
netloy -t app -r osx-arm64 \
  --signing-identity "Developer ID Application: Your Name (ABC123XYZ)" \
  --apple-id "developer@example.com" \
  --apple-team-id "ABC123XYZ" \
  --apple-password "xxxx-xxxx-xxxx-xxxx"

# Sign and notarize DMG
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application: Your Name (ABC123XYZ)" \
  --apple-id "developer@example.com" \
  --apple-team-id "ABC123XYZ" \
  --apple-password "xxxx-xxxx-xxxx-xxxx"
```

**Result:** Fully signed and notarized package that:

- Passes all macOS security checks
- No Gatekeeper warnings
- Can be distributed publicly
- Shows verified developer status

**Use case:** Production releases and public distribution.

---

### Finding Your Signing Credentials

#### 1. Signing Identity

List available signing identities:

```
security find-identity -v -p codesigning
```

Look for "Developer ID Application" certificates.

#### 2. Apple Team ID

Find your Team ID at: [developer.apple.com/account](https://developer.apple.com/account)

It's a 10-character string (e.g., `ABC123XYZ`).

#### 3. App-Specific Password

Generate at: [appleid.apple.com](https://appleid.apple.com)

1. Sign in with your Apple ID
2. Go to "Security" section
3. Generate an app-specific password
4. Copy the generated password (format: `xxxx-xxxx-xxxx-xxxx`)

---

### Validation Rules

**Netloy validates signing arguments:**

- If ONLY `--signing-identity` is provided → Code signing only
- If ALL four arguments are provided → Full signing + notarization
- If PARTIAL arguments (e.g., missing `--apple-team-id`) → **Error: Notarization requires all four arguments**

**Invalid examples:**

```
# ERROR: Missing --apple-team-id
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID" \
  --apple-id "dev@example.com" \
  --apple-password "xxxx-xxxx-xxxx-xxxx"

# ERROR: Missing --apple-password
netloy -t app -r osx-arm64 \
  --signing-identity "Developer ID" \
  --apple-id "dev@example.com" \
  --apple-team-id "ABC123XYZ"
```

---

### Summary Table

| Arguments Provided        | Result                       | Use Case                |
| ------------------------- | ---------------------------- | ----------------------- |
| None                      | Unsigned package             | Development/testing     |
| `--signing-identity` only | Signed only (not notarized)  | Testing signed builds   |
| All four arguments        | Signed and notarized         | Production distribution |
| Partial arguments (1-3)   | Error: Missing required args | Invalid configuration   |

---

### Best Practices

**For Development:**

```
# Quick build without signing
netloy -t app -r osx-arm64
```

**For Testing Signed Builds:**

```
# Sign but don't notarize
netloy -t app -r osx-arm64 \
  --signing-identity "Developer ID Application"
```

**For Production:**

```
# Full signing and notarization
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application: Your Name (TEAM_ID)" \
  --apple-id "developer@example.com" \
  --apple-team-id "ABC123XYZ" \
  --apple-password "xxxx-xxxx-xxxx-xxxx" \
  -y --clean
```

---

### Security Notes

- **Never commit** Apple ID password to version control
- Use environment variables or CI/CD secrets for passwords
- App-specific passwords are safer than your main Apple ID password
- Revoke unused app-specific passwords at [appleid.apple.com](https://appleid.apple.com)

**CI/CD Example:**

```
# Store password in GitHub Secrets
netloy -t dmg -r osx-arm64 \
  --signing-identity "${{ secrets.SIGNING_IDENTITY }}" \
  --apple-id "${{ secrets.APPLE_ID }}" \
  --apple-team-id "${{ secrets.APPLE_TEAM_ID }}" \
  --apple-password "${{ secrets.APPLE_PASSWORD }}" \
  -y
```

---

### Linux Packages

**Build OS:** Linux only

You **cannot** build Linux packages on Windows or macOS.

**Multi-format building:** You can build DEB, RPM, AppImage, and Flatpak packages on the same Ubuntu/Debian machine.

**Required files:**

- `.desktop` file - Desktop entry for application launchers
- `.svg` icon file - Scalable vector icon (required for proper icon display)

**Optional files:**

- `.metainfo.xml` - AppStream metadata (highly recommended for software centers)
- Multiple PNG icons (16×16 to 1024×1024) - Generated automatically if `AutoGenerateIcons = true`

**Important:** When building packages, external tools may require additional dependencies. **Always use `--verbose` flag** to see detailed output and identify missing dependencies:

```
netloy -t <package-type> -r <runtime> --verbose
```

---

### Linux DEB

Debian/Ubuntu packages.

**Build OS:** Linux (Ubuntu, Debian, or derivatives)

**External tools:**

- `dpkg-deb` (usually pre-installed)

**Configuration options:**

```
DebianRecommends = """
libgtk-3-0
libglib2.0-0
"""
```

**Architecture support:**

- ✅ Build x86_64 packages on x86_64
- ✅ Build ARM64 packages on x86_64 (cross-compilation supported)
- ✅ Build ARM32 packages on x86_64 (cross-compilation supported)

**Installation locations:**

- Executable: `/usr/bin/`
- Application files: `/opt/{AppId}/`
- Desktop file: `/usr/share/applications/`
- Icons: `/usr/share/icons/hicolor/`
- Metadata: `/usr/share/metainfo/`

**Example:**

```
netloy -t deb -r linux-x64 --verbose
```

---

### Linux RPM

Red Hat/Fedora/SUSE packages.

**Build OS:** Linux (any distribution with rpmbuild)

**External tools:**

- `rpmbuild` (from `rpm-build` package)

**Configuration options:**

```
RpmRequires = """
gtk3
glib2
"""
RpmAutoReq = false
RpmAutoProv = false
```

**Available properties:**

- `RpmRequires` - Required packages
- `RpmAutoReq` - Enable automatic requirement detection (default: false)
- `RpmAutoProv` - Enable automatic provides detection (default: false)

**Architecture support:**

- ✅ Build x86_64 packages on x86_64
- ✅ Build ARM64 packages on x86_64 (cross-compilation supported)
- ✅ Build ARM32 packages on x86_64 (cross-compilation supported)

**Installation locations:**

- Executable: `/usr/bin/`
- Application files: `/opt/{AppId}/`
- Desktop file: `/usr/share/applications/`
- Icons: `/usr/share/icons/hicolor/`
- Metadata: `/usr/share/metainfo/`

**Example:**

```
netloy -t rpm -r linux-x64 --verbose
```

---

### Linux AppImage

Portable application format for Linux.

**Build OS:** Linux

**External tools:**

- `appimagetool` - **Must be installed manually**

**Important:** Netloy does **NOT** automatically download `appimagetool`. You must install it manually:

```
# Download appimagetool
wget https://github.com/AppImage/appimagetool/releases/download/continuous/appimagetool-x86_64.AppImage

# Make it executable
chmod +x appimagetool-x86_64.AppImage

# Move to system path
sudo mv appimagetool-x86_64.AppImage /usr/local/bin/appimagetool
```

**Configuration options:**

```
AppImageArgs = "--no-appstream --sign"
```

**Architecture support:**

- ✅ Build x86_64 AppImage on x86_64
- ❌ Build ARM64 AppImage on x86_64 (cross-compilation **NOT** supported)

**Important:** AppImage **must** be built on the same architecture as the target. Use ARM64 build machine for ARM64 AppImages.

**Installation:**
AppImages are self-contained and don't require installation. Users can run them directly:

```
chmod +x MyApp.AppImage
./MyApp.AppImage
```

**Example:**

```
netloy -t appimage -r linux-x64 --verbose
```

---

### Linux Flatpak

Sandboxed application format for Linux.

**Build OS:** Linux

**External tools:**

- `flatpak-builder` (install via package manager)
- `flatpak` runtime

**Configuration options:**

```
FlatpakPlatformRuntime = org.freedesktop.Platform
FlatpakPlatformSdk = org.freedesktop.Sdk
FlatpakPlatformVersion = 23.08
FlatpakFinishArgs = """
--share=network
--share=ipc
--socket=x11
--socket=wayland
--device=dri
"""
FlatpakBuilderArgs = "--force-clean --ccache"
FlatpakRuntimeRepo = https://flathub.org/repo/flathub.flatpakrepo
FlatpakGpgSign = KEYID
FlatpakGpgHomedir = /path/to/gpg/home
```

**Available properties:**

- `FlatpakPlatformRuntime` - Runtime to use (e.g., org.freedesktop.Platform)
- `FlatpakPlatformSdk` - SDK to use (e.g., org.freedesktop.Sdk)
- `FlatpakPlatformVersion` - Version of platform/SDK (e.g., 23.08)
- `FlatpakFinishArgs` - Permission arguments
- `FlatpakBuilderArgs` - Additional flatpak-builder arguments
- `FlatpakRuntimeRepo` - Runtime repository URL
- `FlatpakGpgSign` - GPG key ID for signing
- `FlatpakGpgHomedir` - GPG home directory

**Architecture support:**

- ✅ Build x86_64 Flatpak on x86_64
- ❌ Build ARM64 Flatpak on x86_64 (cross-compilation **NOT** supported)

**Important:** Flatpak **must** be built on the same architecture as the target.

**Manifest:**
Netloy automatically generates the Flatpak manifest file. You don't need to create it manually.

**Installation:**

```
flatpak install MyApp.flatpak
flatpak run com.example.MyApp
```

**Example:**

```
netloy -t flatpak -r linux-x64 --verbose
```

---

### Linux Pacman

Arch Linux package format.

**Build OS:** Arch Linux **only**

**External tools:**

- `makepkg` (built-in to Arch Linux)

**Important:** Pacman packages **cannot** be built on Ubuntu/Debian. You must use an Arch-based system (Arch Linux, Manjaro, EndeavourOS, etc.).

**Configuration options:**

```
ArchDepends = """
gtk3
glib2
"""
ArchOptDepends = """
libnotify: Desktop notifications
libappindicator-gtk3: System tray support
"""
```

**Cross-Architecture Building:**

Netloy **intentionally does NOT support** cross-architecture building for Pacman packages. While technically possible using the `--ignorearch` flag in makepkg, this would create packages that:

- Install successfully on incompatible systems
- **Fail to run** due to architecture mismatch

The `--ignorearch` flag is commented out in the source code for user safety. Always build Pacman packages on the target architecture.

**Architecture support:**

- ✅ Build x86_64 packages on x86_64
- ✅ Build ARM64 packages on ARM64
- ❌ Cross-compilation is **intentionally disabled** for safety

**Installation:**

```
sudo pacman -U MyApp.pkg.tar.zst
```

**Example:**

```
netloy -t pacman -r linux-x64 --verbose
```

---

## Portable Archives

Cross-platform compressed archives.

**Build OS:** **Must match target platform**

**Format:**

- Windows: `.zip`
- Linux/macOS: `.tar.gz`

**Important Limitation:**

Portable packages can **ONLY** be built on their target operating system:

- Windows ZIP: Must be built **on Windows**
- Linux TAR.GZ: Must be built **on Linux**
- macOS TAR.GZ: Must be built **on macOS**

**Cross-platform building is NOT supported.** You **cannot** build:

- Linux portable packages on macOS
- macOS portable packages on Linux
- Windows portable packages on Linux/macOS

**No installation required** - extract and run.

**Example:**

```
netloy -t portable -r linux-x64 --verbose
```

---

## Cross-Platform Build Matrix

### Recommended Build Strategy

For full cross-platform support, use CI/CD with multiple runners:

**Windows runner:**

- Build: EXE, MSI, Portable (Windows)

**macOS runner:**

- Build: APP, DMG, Portable (macOS)

**Linux runner (x86_64):**

- Build: DEB (x64, ARM64), RPM (x64, ARM64), AppImage (x64), Flatpak (x64), Portable (Linux x64)

**Linux runner (ARM64):**

- Build: AppImage (ARM64), Flatpak (ARM64), Portable (Linux ARM64)

**Arch Linux runner:**

- Build: Pacman (x64 or ARM64, depending on runner architecture)

---

## Architecture-Specific Considerations

### x86_64 (64-bit Intel/AMD)

Most common desktop architecture. Fully supported on all platforms.

**Runtimes:**

- `win-x64` - Windows x64
- `linux-x64` - Linux x64
- `osx-x64` - macOS Intel

---

### ARM64 (64-bit ARM)

Modern ARM processors (Apple Silicon, Raspberry Pi 4+, many tablets).

**Runtimes:**

- `win-arm64` - Windows ARM64
- `linux-arm64` - Linux ARM64
- `osx-arm64` - macOS Apple Silicon

**Cross-compilation support:**

- ✅ DEB: Can build ARM64 on x64
- ✅ RPM: Can build ARM64 on x64
- ✅ Portable: Can build ARM64 on x64
- ❌ AppImage: Must build on ARM64
- ❌ Flatpak: Must build on ARM64
- ❌ Pacman: Must build on ARM64

---

### ARM32 (32-bit ARM)

Older ARM devices (Raspberry Pi 3 and earlier).

**Runtimes:**

- `linux-arm` - Linux ARM32

**Limited support:**

- ✅ DEB: Can build ARM32 on x64
- ✅ RPM: Can build ARM32 on x64
- ✅ Portable: Can build ARM32 on x64
- ❌ Most other formats not tested

---

## Icon Requirements by Platform

### Windows (EXE, MSI)

**Required:** `.ico` file

Create with multiple sizes embedded:

- 16×16, 32×32, 48×48, 256×256

**Tools:**

- [ImageMagick](https://imagemagick.org/)
- [ICO Convert](https://icoconvert.com/)

---

### macOS (APP, DMG)

**Required:** `.icns` file

Create with Apple's `iconutil` or online converters.

**Standard sizes:**

- 16×16, 32×32, 128×128, 256×256, 512×512, 1024×1024 (with @2x variants)

---

### Linux (DEB, RPM, AppImage, Flatpak, Pacman)

**Required:** `.svg` file (scalable vector graphics)

**Optional but recommended:** PNG files in standard sizes

- 16×16, 32×32, 48×48, 64×64, 128×128, 256×256, 512×512

**Auto-generation:** Set `AutoGenerateIcons = true` to generate PNG sizes from a single `1024x1024.png`

---

## External Tool Installation

### Windows

**Inno Setup (for EXE):**

```
# Download from https://jrsoftware.org/isinfo.php
# Or use Chocolatey:
choco install innosetup
```

**WiX Toolset (for MSI):**
No installation needed - Netloy downloads it automatically.

---

### Linux

**Ubuntu/Debian:**

```
# For DEB packages
sudo apt install dpkg-dev

# For RPM packages
sudo apt install rpm

# For AppImage - install manually (see AppImage section above)

# For Flatpak
sudo apt install flatpak flatpak-builder
```

**Arch Linux:**

```
# For Pacman packages
sudo pacman -S base-devel

# Makepkg is included in base-devel
```

---

### macOS

All required tools are built-in. No additional installation needed.

For code signing, you need:

- Apple Developer account
- Valid code signing certificate
- App-specific password from [appleid.apple.com](https://appleid.apple.com/)

---

## Platform-Specific Configuration

### Windows-Only Options

```
# Common options
SetupGroupName = My Applications
SetupAdminInstall = true
SetupCommandPrompt = MyApp Command Prompt
SetupMinWindowsVersion = 10
SetupSignTool = signtool.exe sign /f certificate.pfx /p password
MsiUpgradeCode = {12345678-1234-1234-1234-123456789012}
SetupUninstallScript = scripts/uninstall.bat

# EXE-specific
ExeWizardImageFile = Deploy/wizard.bmp
ExeWizardSmallImageFile = Deploy/wizard-small.bmp
SetupPasswordEncryption = MySecretPassword

# MSI-specific
MsiUiBanner = Deploy/banner.bmp
MsiUiDialog = Deploy/dialog.bmp

# Advanced options
SetupCloseApplications = true
SetupRestartIfNeeded = false
AssociateFiles = true
FileExtension = .myapp
ContextMenuIntegration = true
ContextMenuText = Open with MyApp
SetupStartOnWindowsStartup = true
```

See [Configuration Reference](Configuration-Reference.md) for complete details.

---

### macOS-Only Options

**Configuration file:**

```
MacOsInfoPlist = Deploy/Info.plist
MacOsEntitlements = Deploy/MyApp.entitlements
```

**Command-line arguments for code signing:**

```
--signing-identity "Developer ID Application: Your Name (TEAM_ID)"
--apple-id "your@email.com"
--apple-team-id "TEAM_ID"
--apple-password "app-specific-password"
```

**Important:** Code signing and notarization options are **command-line arguments only**. They are not available as configuration file properties.

---

### Linux-Only Options

```
# Desktop integration
DesktopFile = Deploy/MyApp.desktop
MetaFile = Deploy/MyApp.metainfo.xml

# DEB-specific
DebianRecommends = """
libicu72
libssl3
"""

# RPM-specific
RpmRequires = """
libicu
openssl
"""
RpmAutoReq = false
RpmAutoProv = false

# Flatpak-specific
FlatpakPlatformRuntime = org.freedesktop.Platform
FlatpakPlatformVersion = 23.08
FlatpakPlatformSdk = org.freedesktop.Sdk
FlatpakFinishArgs = """
--share=network
--socket=x11
"""
FlatpakBuilderArgs = "--force-clean"
FlatpakRuntimeRepo = https://flathub.org/repo/flathub.flatpakrepo
FlatpakGpgSign = KEYID
FlatpakGpgHomedir = /path/to/gpg/home

# AppImage-specific
AppImageArgs = "--no-appstream"

# Arch-specific
ArchDepends = """
icu
openssl
"""
ArchOptDepends = """
ttf-liberation: for better font rendering
"""
```

See [Configuration Reference](Configuration-Reference.md) for complete details.

---

## Troubleshooting

### "Package type not supported on this OS"

You're trying to build a package on an incompatible OS. Examples:

- Building MSI on Linux
- Building DEB on Windows
- Building DMG on Linux

**Solution:** Use the correct OS for your target package type (see table at top of page).

---

### "Required tool not found"

External tool is missing.

**Solution:**

- **Windows EXE:** Install Inno Setup
- **Linux RPM:** Install `rpm-build`
- **Linux AppImage:** Install `appimagetool` manually
- **Linux Flatpak:** Install `flatpak-builder`

**Always use `--verbose`** flag to see detailed error messages from external tools.

---

### "Icon file not found"

Required icon format is missing.

**Solution:**

- Windows needs `.ico`
- macOS needs `.icns`
- Linux needs `.svg` (required) and optionally PNG files

---

### "Cannot build ARM64 AppImage on x64"

AppImage doesn't support cross-compilation.

**Solution:** Use an ARM64 build machine or VM, or skip AppImage for ARM64.

---

### "Cannot build Pacman on Ubuntu"

Pacman packages require Arch Linux.

**Solution:** Use an Arch-based distribution or Docker container with Arch Linux.

---

### "Cannot build portable package for different OS"

Portable packages must be built on their target OS.

**Solution:**

- Use Windows runner for Windows portable packages
- Use Linux runner for Linux portable packages
- Use macOS runner for macOS portable packages

---

## See Also

- [Configuration Reference](Configuration-Reference.md) - All platform-specific options
- [Icon Management](Icon-Management.md) - Creating platform-specific icons
- [Desktop Integration](Desktop-Integration.md) - Desktop files and metadata
- [Getting Started](Getting-Started.md) - Quick start guide
