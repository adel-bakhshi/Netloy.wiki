# Configuration Reference

This page provides a complete reference for all options available in the `.netloy` configuration file. Each option is documented with its purpose, usage, and examples.

> **Tip:** Use `netloy --help conf --verbose` to view this information directly in your terminal.

---

## File Format

The `.netloy` configuration file uses a simple key-value format:

```
# Comments start with #
Key = Value

# Multi-line values use triple quotes
MultiLineKey = """
Line 1
Line 2
Line 3
"""
```

- Keys are **case-sensitive**
- Values can contain [macros](Macro-System) like `${APP_VERSION}`
- Paths are relative to the configuration file location unless absolute

---

## APP PREAMBLE

### AppBaseName

**Type:** String (Required)

Mandatory application base name. This **MUST BE** the base name of the main executable file. It should **NOT** include any directory part or extension (i.e., do not append `.exe` or `.dll`). It should not contain spaces or invalid filename characters.

**Example:**

```
AppBaseName = MyApp
```

---

### AppFriendlyName

**Type:** String (Required)

Mandatory application friendly name displayed to users in installers, shortcuts, and desktop environments.

**Example:**

```
AppFriendlyName = My Awesome Application
```

---

### AppId

**Type:** String (Required)

Mandatory application ID in reverse DNS form. This should stay constant for the lifetime of the software.

**Format:** `com.example.app` (reverse domain notation)

**Example:**

```
AppId = com.example.myapp
```

---

### AppVersionRelease

**Type:** String (Required)

Mandatory application version and package release in the form `VERSION[RELEASE]`. Use optional square brackets to denote package release (e.g., `1.2.3[1]`). Release refers to a change to the deployment package rather than the application itself. If the release part is absent (e.g., `1.2.3`), the release value defaults to `1`.

**Note:** The version-release value may be overridden from the command line using `--app-version`.

**Examples:**

```
AppVersionRelease = 1.0.0
AppVersionRelease = 1.2.3[1]
AppVersionRelease = 2.0.0-beta[2]
```

---

### AppShortSummary

**Type:** String (Required)

Mandatory single-line application summary text in default English language. Used in package managers and software centers.

**Example:**

```
AppShortSummary = A powerful image editing tool
```

---

### AppDescription

**Type:** Multi-line String (Required)

Multi-line (surround with triple quotes `"""`) application description which provides a longer explanation than `AppShortSummary` in the default language. Optional but **recommended**.

Text separated by an empty line will be treated as separate paragraphs. Avoid complex formatting and do not use HTML or Markdown other than list items beginning with `*` or `-`.

This content is used by package builders where supported (RPM, DEB) and populates the `${APPSTREAM_DESCRIPTION_XML}` element in AppStream metadata.

**Example:**

```
AppDescription = """
This is a comprehensive image editor designed for professionals.

Features include:
- Advanced layer support
- Non-destructive editing
- RAW format support
"""
```

---

### AppLicenseId

**Type:** String (Required)

Mandatory application license ID. This should be one of the recognized [SPDX license identifiers](https://spdx.org/licenses/), such as `MIT`, `GPL-3.0-or-later`, or `Apache-2.0`. For a proprietary or custom license, use `LicenseRef-Proprietary` or `LicenseRef-LICENSE`.

**Example:**

```
AppLicenseId = MIT
```

---

### AppLicenseFile

**Type:** File Path (Optional)

Optional path to application copyright/license text file. If provided, it will be packaged with the application and used with package builders where supported.

**Example:**

```
AppLicenseFile = LICENSE.txt
```

---

### AppChangeFile

**Type:** File Path (Optional)

Optional path to application changelog file.

**Important:** If given, this file should follow the format used in the [CHANGES](https://github.com/yourusername/netloy/blob/main/CHANGES) file:

```
+ Version <Version> (DATE)

- Change description
- Another change
```

**Example changelog format:**

```
+ Version 1.0.0 (2025-01-15)

- Initial release
- Feature A added
- Bug fix B

+ Version 0.9.0 (2024-12-01)

- Beta release
- Feature C
```

Formatted information will be parsed and used to expand the `${APPSTREAM_CHANGELOG_XML}` macro for AppStream metadata. The given file will also be packaged with the application verbatim.

**Example:**

```
AppChangeFile = CHANGES
```

---

## PUBLISHER

### PublisherName

**Type:** String (Required)

Mandatory publisher, group, or creator name.

**Example:**

```
PublisherName = Acme Corporation
```

---

### PublisherId

**Type:** String (Optional, Recommended)

Publisher ID in reverse DNS form. Invariably, this would be the same as `AppId` excluding the app leaf name. The value populates the `${PUBLISHER_ID}` macro used in AppStream metainfo. If omitted, defaults to the leading parts of `AppId`.

**It is highly recommended to specify this value explicitly.**

**Example:**

```
PublisherId = com.example
```

---

### PublisherCopyright

**Type:** String (Required)

Copyright statement for the application.

**Example:**

```
PublisherCopyright = Copyright © 2025 Acme Corporation
```

---

### PublisherLinkName

**Type:** String (Optional)

Optional publisher or application web-link name.

**Note:** Windows Setup packages require both `PublisherLinkName` and `PublisherLinkUrl` to include the link as an item in program menu entries. Do not modify the name in updates, as it may leave old entries in installations.

**Example:**

```
PublisherLinkName = Visit Our Website
```

---

### PublisherLinkUrl

**Type:** URL (Optional, Recommended)

Publisher or application web-link URL. Although optional, it should be considered **mandatory** if using `MetaFile` (AppStream metadata).

**Example:**

```
PublisherLinkUrl = https://example.com
```

---

### PublisherEmail

**Type:** Email (Optional, Recommended)

Publisher or maintainer email contact. Although optional, some package builders (e.g., DEB) require it and may warn or fail unless provided.

**Example:**

```
PublisherEmail = contact@example.com
```

---

## DESKTOP INTEGRATION

### DesktopNoDisplay

**Type:** Boolean (Optional, Default: `false`)

Boolean (`true` or `false`) which indicates whether the application is hidden on the desktop. It is used to populate the `NoDisplay` field of the `.desktop` file.

Setting to `true` will also cause the main application Start Menu entry to be omitted for Windows Setup.

**Example:**

```
DesktopNoDisplay = false
```

---

### DesktopTerminal

**Type:** Boolean (Optional, Default: `false`)

Boolean (`true` or `false`) which indicates whether the application runs in the terminal rather than providing a GUI. It is used to populate the `Terminal` field of the `.desktop` file.

**Example:**

```
DesktopTerminal = false
```

---

### DesktopFile

**Type:** File Path (Required for Linux packages)

Path to a Linux desktop file. This file is **required** for Linux packages (DEB, RPM, AppImage, Flatpak, Pacman).

The `.desktop` file **MUST** contain the line `Exec=${INSTALL_EXEC}` to use the correct install location. Other macros may be used to help automate the content.

**Note:** Netloy can generate a desktop file template using:

```
netloy --new desktop --output-path Deploy/MyApp.desktop
```

See [freedesktop.org desktop entry spec](https://specifications.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html).

**Example:**

```
DesktopFile = Deploy/MyApp.desktop
```

**Desktop file example:**

```
[Desktop Entry]
Type=Application
Version=1.5
Name=${APP_FRIENDLY_NAME}
Comment=${APP_SHORT_SUMMARY}
Exec=${INSTALL_EXEC}
Icon=${APP_ID}
Terminal=false
Categories=${DESKTOP_CATEGORIES}
Keywords=${APP_KEYWORDS}
StartupNotify=true
```

---

### StartCommand

**Type:** String (Optional)

Optional command name to start the application from the terminal. If, for example, `AppBaseName` is `Com.Example.HelloWorld`, the value here may be set to a simpler and/or lower-case variant such as `helloworld`.

It must not contain spaces or invalid filename characters. Do not add any extension such as `.exe`. If empty, the application will not be in the PATH and cannot be started from the command line.

For Windows Setup packages, see also `SetupCommandPrompt`. `StartCommand` is not supported for all package kinds (e.g., Flatpak).

**Default:** Empty (none)

**Example:**

```
StartCommand = myapp
```

---

### PrimeCategory

**Type:** String (Optional)

Optional category for the application. The value should be one of the recognized [Freedesktop top-level categories](https://specifications.freedesktop.org/menu-spec/latest/apa.html), such as `Audio`, `Development`, `Game`, `Office`, `Utility`, etc.

Only a single value should be provided here which will be used (where supported) to populate metadata. The default is empty.

**Example:**

```
PrimeCategory = Development
```

---

### MetaFile

**Type:** File Path (Optional, Recommended)

Path to AppStream metadata file. It is optional but **recommended** as it is used by software centers.

**Note:** The contents of the file may use macro variables. Use `netloy --help macro` for reference.

**Note:** Netloy can generate a metainfo file template using:

```
netloy --new metainfo --output-path Deploy/MyApp.metainfo.xml
```

See [AppImage AppStream documentation](https://docs.appimage.org/packaging-guide/optional/appstream.html).

**Example:**

```
MetaFile = Deploy/MyApp.metainfo.xml
```

---

### IconFiles

**Type:** Multi-line String (Required)

Icon file paths. The value may include multiple filenames separated with semicolon or given in multi-line form. Valid types are **SVG**, **PNG**, **ICO**, and **ICNS** (ICO ignored on Linux).

**Note:** The inclusion of a scalable SVG is preferable on Linux. PNGs must be one of the standard sizes and **MUST** include the size in the filename in the form `name.32x32.png` (not `name.32.png`).

**Example with specific sizes:**

```
IconFiles = """
Deploy/app-logo.16x16.png
Deploy/app-logo.24x24.png
Deploy/app-logo.32x32.png
Deploy/app-logo.48x48.png
Deploy/app-logo.64x64.png
Deploy/app-logo.svg
Deploy/app-logo.ico
Deploy/app-logo.icns
"""
```

---

### AutoGenerateIcons

**Type:** Boolean (Optional, Default: `false`)

Boolean (`true` or `false`) which enables automatic icon generation. When set to `true`, you only need to provide a source PNG image (1024×1024 recommended) in `IconFiles`, and Netloy will automatically generate all required PNG icon sizes for different platforms (16×16, 24×24, 32×32, 48×48, 64×64, 96×96, 128×128, 256×256, 512×512).

**Note:** SVG (Linux), ICO (Windows), and ICNS (macOS) formats are **NOT** generated automatically and must be provided separately by the user.

This feature simplifies PNG icon management for Linux packages (DEB, RPM, AppImage, Flatpak, Pacman) while maintaining consistent sizing.

**Example usage:**

```
AutoGenerateIcons = true
IconFiles = """
Deploy/app-logo.1024x1024.png
Deploy/app-logo.svg
Deploy/app-logo.ico
Deploy/app-logo.icns
"""
```

---

## DOTNET PUBLISH

### DotnetProjectPath

**Type:** File/Directory Path (Optional)

Path (relative to this file) to the .NET project (`.csproj`) file or the directory containing it.

**Behavior:**

- If **empty** (`DotnetProjectPath = `), `dotnet publish` is disabled. Use this when packaging non-.NET projects with `--binary-path`.
- If **provided**, it must point to a `.csproj` file or directory containing one.
- Can also be overridden via command-line argument `--project-path`.

**Example for .NET projects:**

```
DotnetProjectPath = ./src/MyApp/MyApp.csproj
```

**For non-.NET projects (using --binary-path):**

```
DotnetProjectPath =
```

---

### DotnetPublishArgs

**Type:** String (Optional)

Optional arguments supplied to `dotnet publish`. Do **NOT** include `-r` (runtime) or `-c` (configuration) here, as they will be added according to command-line arguments.

Typically you want as a minimum: `-p:Version=${APP_VERSION} --self-contained true`

Additional useful arguments include:

- `-p:DebugType=None`
- `-p:DebugSymbols=false`
- `-p:PublishSingleFile=true`
- `-p:PublishReadyToRun=true`
- `-p:PublishTrimmed=true`
- `-p:TrimMode=link`

**Note:** This value may use macro variables. Use `netloy --help macro` for reference.

See [dotnet publish documentation](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish).

**Example:**

```
DotnetPublishArgs = -p:Version=${APP_VERSION} --self-contained true -p:PublishSingleFile=true
```

---

### DotnetPostPublish

**Type:** Script Path (Optional)

Post-publish or standalone build command on Linux (ignored on Windows). It is called after `dotnet publish` but before the final output is built.

This could, for example, be a script which copies additional files into the build directory given by `${PUBLISH_OUTPUT_DIRECTORY}`. The working directory will be the location of this file.

**Note:** This value may use macro variables. Additionally, scripts may use these as environment variables. Use `netloy --help macro` for reference.

**Example:**

```
DotnetPostPublish = ./scripts/post-build.sh
```

---

### DotnetPostPublishOnWindows

**Type:** Script Path / Commands (Optional)

Post-publish or standalone build command on Windows (ignored on Linux). This should perform the equivalent operation, as required, as `DotnetPostPublish`, but using DOS commands and batch scripts.

Multiple commands may be specified, separated by semicolon or given in multi-line form.

**Note:** This value may use macro variables. Additionally, scripts may use these as environment variables. Use `netloy --help macro` for reference.

**Example:**

```
DotnetPostPublishOnWindows = scripts\post-build.bat
```

---

## PACKAGE OUTPUT

### PackageName

**Type:** String (Optional, Recommended)

Optional package name (excludes version, etc.). If empty, defaults to `AppBaseName`. However, it is used not only to specify the base output filename but to identify the application in DEB and RPM packages.

You may wish, therefore, to ensure that the value represents a unique name. Naming requirements are strict and must contain only alphanumeric characters, `-`, and `.`.

**Example:**

```
PackageName = myapp
```

---

### OutputDirectory

**Type:** Directory Path (Optional)

Output directory or subdirectory relative to this file. It will be created if it does not exist and will contain the final deploy output files. If empty, it defaults to the location of this file.

**Example:**

```
OutputDirectory = ./output
```

---

## APPIMAGE OPTIONS

### AppImageArgs

**Type:** String (Optional)

Additional arguments for use with `appimagetool`. Useful for signing. Default is empty.

**Example:**

```
AppImageArgs = --sign
```

---

## FLATPAK OPTIONS

### FlatpakPlatformRuntime

**Type:** String (Required for Flatpak)

The runtime platform. Invariably for .NET (inc. Avalonia), this should be `org.freedesktop.Platform`.

Refer to [Flatpak Available Runtimes](https://docs.flatpak.org/en/latest/available-runtimes.html).

**Example:**

```
FlatpakPlatformRuntime = org.freedesktop.Platform
```

---

### FlatpakPlatformSdk

**Type:** String (Required for Flatpak)

The platform SDK. Invariably for .NET (inc. Avalonia) applications, this should be `org.freedesktop.Sdk`. The SDK must be installed on the build system.

**Example:**

```
FlatpakPlatformSdk = org.freedesktop.Sdk
```

---

### FlatpakPlatformVersion

**Type:** String (Required for Flatpak)

The platform runtime version. The latest available version may change periodically. Refer to Flatpak documentation.

**Example:**

```
FlatpakPlatformVersion = 23.08
```

---

### FlatpakFinishArgs

**Type:** Multi-line String (Optional)

Additional finish arguments for Flatpak manifest. Used to specify permissions and access requirements. Each argument should be on a separate line.

**Example:**

```
FlatpakFinishArgs = """
--share=network
--socket=x11
--socket=wayland
--device=dri
--filesystem=home
"""
```

---

### FlatpakBuilderArgs

**Type:** String (Optional)

Additional arguments for `flatpak-builder`.

**Example:**

```
FlatpakBuilderArgs = --force-clean
```

---

### FlatpakRuntimeRepo

**Type:** URL (Optional)

URL to the Flatpak runtime repository. If not specified, uses the default Flathub repository.

**Example:**

```
FlatpakRuntimeRepo = https://flathub.org/repo/flathub.flatpakrepo
```

---

### FlatpakGpgSign

**Type:** String (Optional)

GPG key ID for signing Flatpak packages.

**Example:**

```
FlatpakGpgSign = ABCD1234
```

---

### FlatpakGpgHomedir

**Type:** Directory Path (Optional)

Path to GPG home directory for signing.

**Example:**

```
FlatpakGpgHomedir = ~/.gnupg
```

---

## RPM OPTIONS

### RpmAutoReq

**Type:** Boolean (Optional, Default: `true`)

Boolean (`true` or `false`) for automatic dependency detection in RPM packages.

**Example:**

```
RpmAutoReq = true
```

---

### RpmAutoProv

**Type:** Boolean (Optional, Default: `true`)

Boolean (`true` or `false`) for automatic provides detection in RPM packages.

**Example:**

```
RpmAutoProv = true
```

---

### RpmRequires

**Type:** Multi-line String (Optional)

List of RPM package dependencies. Each dependency should be specified on a separate line.

**Example:**

```
RpmRequires = """
libicu
libssl
gtk3
"""
```

---

## DEBIAN OPTIONS

### DebianRecommends

**Type:** Multi-line String (Optional)

List of recommended Debian packages. Each package should be specified on a separate line.

**Example:**

```
DebianRecommends = """
fonts-liberation
ca-certificates
libgtk-3-0
"""
```

---

## ARCH OPTIONS

### ArchDepends

**Type:** Multi-line String (Optional)

List of Arch Linux package dependencies. Each dependency should be specified on a separate line.

**Example:**

```
ArchDepends = """
icu
openssl
gtk3
"""
```

---

### ArchOptDepends

**Type:** Multi-line String (Optional)

List of optional Arch Linux dependencies with descriptions. Each entry should be on a separate line in the format `package: description`.

**Example:**

```
ArchOptDepends = """
ttf-liberation: for better font rendering
libappindicator-gtk3: for system tray support
"""
```

---

## MACOS OPTIONS

### MacOsInfoPlist

**Type:** File Path (Required for macOS packages)

Path to macOS `Info.plist` file. This file is **required** for macOS packages and must be provided by the user.

**Note:** Netloy can generate an Info.plist template using:

```
netloy --new plist --output-path Deploy/Info.plist
```

The `Info.plist` file may use macro variables such as `${APP_FRIENDLY_NAME}`, `${APP_VERSION}`, `${APP_ID}`, etc.

**Example:**

```
MacOsInfoPlist = Deploy/Info.plist
```

**Info.plist example:**

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleName</key>
    <string>${APP_FRIENDLY_NAME}</string>
    <key>CFBundleDisplayName</key>
    <string>${APP_FRIENDLY_NAME}</string>
    <key>CFBundleIdentifier</key>
    <string>${APP_ID}</string>
    <key>CFBundleVersion</key>
    <string>${APP_VERSION}</string>
    <key>CFBundlePackageType</key>
    <string>APPL</string>
    <key>CFBundleExecutable</key>
    <string>${APP_BASE_NAME}</string>
    <key>CFBundleIconFile</key>
    <string>${APP_BASE_NAME}.icns</string>
</dict>
</plist>
```

---

### MacOsEntitlements

**Type:** File Path (Optional)

Path to macOS entitlements file for code signing and sandboxing.

**Note:** Netloy can generate an entitlements template using:

```
netloy --new entitlements --output-path Deploy/MyApp.entitlements
```

**Example:**

```
MacOsEntitlements = Deploy/MyApp.entitlements
```

---

## WINDOWS SETUP OPTIONS

### SetupGroupName

**Type:** String (Optional)

Optional Start Menu folder name for Windows installers. If empty, defaults to `AppBaseName`.

**Example:**

```
SetupGroupName = My Applications
```

---

### SetupAdminInstall

**Type:** Boolean (Optional, Default: `false`)

Boolean (`true` or `false`) which determines whether the installer requires administrator privileges. If `true`, installs to Program Files; if `false`, installs to user directory.

**Important:** File associations and context menu integration require `SetupAdminInstall = true`.

**Example:**

```
SetupAdminInstall = true
```

---

### SetupCommandPrompt

**Type:** String (Optional)

Optional command prompt title for Windows. If specified, a batch file will be created to launch a command prompt in the application directory.

**Example:**

```
SetupCommandPrompt = MyApp Developer Console
```

---

### SetupMinWindowsVersion

**Type:** Number (Optional, Default: `10`)

Minimum Windows version required (e.g., `10` for Windows 10, `11` for Windows 11).

**Example:**

```
SetupMinWindowsVersion = 10
```

---

### SetupSignTool

**Type:** String (Optional)

Path to SignTool.exe and arguments for code signing Windows executables.

**Example:**

```
SetupSignTool = signtool.exe sign /f certificate.pfx /p password
```

---

### MsiUpgradeCode

**Type:** GUID (Optional, Recommended for MSI)

A unique GUID that identifies your application across versions. This is critical for MSI upgrades. If not specified, a GUID will be generated deterministically from `AppId`.

**Important:** Once set, this value should **never** change for the lifetime of your application.

**Example:**

```
MsiUpgradeCode = {12345678-1234-1234-1234-123456789012}
```

---

### SetupUninstallScript

**Type:** File Path (Optional)

Path to a script that will be executed during uninstallation.

**Example:**

```
SetupUninstallScript = scripts/uninstall.bat
```

---

## WINDOWS SETUP - ADVANCED OPTIONS

### SetupPasswordEncryption

**Type:** String (Optional)

Password for encrypting installer media (Inno Setup only). WiX v3 does not support this option.

**Example:**

```
SetupPasswordEncryption = MySecretPassword
```

---

### ExeWizardImageFile

**Type:** File Path (Optional)

Path to custom wizard image for Inno Setup installer (EXE). Image should be 164×314 pixels.

**Example:**

```
ExeWizardImageFile = Deploy/wizard.bmp
```

---

### ExeWizardSmallImageFile

**Type:** File Path (Optional)

Path to custom small wizard image for Inno Setup installer (EXE). Image should be 55×55 pixels.

**Example:**

```
ExeWizardSmallImageFile = Deploy/wizard-small.bmp
```

---

### MsiUiBanner

**Type:** File Path (Optional)

Path to custom banner image for MSI installer. Image should be 493×58 pixels.

**Example:**

```
MsiUiBanner = Deploy/banner.bmp
```

---

### MsiUiDialog

**Type:** File Path (Optional)

Path to custom dialog background image for MSI installer. Image should be 493×312 pixels.

**Example:**

```
MsiUiDialog = Deploy/dialog.bmp
```

---

### SetupCloseApplications

**Type:** Boolean (Optional, Default: `true`)

Boolean (`true` or `false`) which instructs the installer to close running instances of the application before installation.

**Example:**

```
SetupCloseApplications = true
```

---

### SetupRestartIfNeeded

**Type:** Boolean (Optional, Default: `false`)

Boolean (`true` or `false`) which prompts for system restart if required after installation.

**Example:**

```
SetupRestartIfNeeded = false
```

---

### AssociateFiles

**Type:** Boolean (Optional, Default: `false`)

Boolean (`true` or `false`) which enables file association for the application.

**Important:** Requires `SetupAdminInstall = true`.

**Example:**

```
AssociateFiles = true
FileExtension = .myfile
```

---

### FileExtension

**Type:** String (Optional)

File extension to associate with the application (used when `AssociateFiles = true`).

**Example:**

```
FileExtension = .myfile
```

---

### ContextMenuIntegration

**Type:** Boolean (Optional, Default: `false`)

Boolean (`true` or `false`) which adds a context menu entry for the application.

**Important:** Requires `SetupAdminInstall = true`.

**Example:**

```
ContextMenuIntegration = true
ContextMenuText = Open with MyApp
```

---

### ContextMenuText

**Type:** String (Optional)

Text displayed in the context menu (used when `ContextMenuIntegration = true`).

**Example:**

```
ContextMenuText = Open with MyApp
```

---

### SetupStartOnWindowsStartup

**Type:** Boolean (Optional, Default: `false`)

Boolean (`true` or `false`) which adds the application to Windows startup.

**Example:**

```
SetupStartOnWindowsStartup = false
```

---

## CONFIGURATION OPTIONS

### ConfigVersion

**Type:** String (Read-only)

Configuration file format version. Automatically set by Netloy. Do not modify manually.

**Example:**

```
ConfigVersion = 1.0.0
```

---

## See Also

- [Macro System](Macro-System) - Learn about available macros and how to use them
- [Getting Started](Getting-Started) - Basic usage and examples
- [Package Types](Package-Types) - Platform-specific packaging guides
