# Macro System

Netloy provides a powerful macro system that allows you to use dynamic variables in configuration files, templates, and scripts. Macros are automatically expanded during the build process.

## Macro Syntax

Macros use the `${MACRO_NAME}` syntax:

```
DotnetPublishArgs = -p:Version=${APP_VERSION} --self-contained true
```

---

## Using Macros in Scripts

Netloy provides **two ways** to use macro values in post-publish scripts:

### Method 1: String Replacement (`${MACRO_NAME}`)

Netloy reads your script file, replaces all `${MACRO_NAME}` occurrences with actual values, and then executes the modified script.

**Bash script example:**

```
#!/bin/bash
echo "Building version ${APP_VERSION}"
# After replacement: echo "Building version 1.2.3"
```

**Batch script example:**

```
@echo off
echo Building version ${APP_VERSION}
REM After replacement: echo Building version 1.2.3
```

### Method 2: Environment Variables

All macros are also set as **environment variables** that can be accessed directly in your scripts:

**Windows Batch:**

```
echo %APP_VERSION%
set OUTPUT=%PUBLISH_OUTPUT_DIRECTORY%
```

**Windows PowerShell:**

```
Write-Host $env:APP_VERSION
$output = $env:PUBLISH_OUTPUT_DIRECTORY
```

**Linux/macOS Bash:**

```
echo $APP_VERSION
OUTPUT=$PUBLISH_OUTPUT_DIRECTORY
```

### Which Method to Use?

- Use **Method 1** (`${...}`) for static content, configuration files, or guaranteed value substitution
- Use **Method 2** (Environment Variables) for dynamic scripts with conditional logic, loops, or calling other programs
- **You can mix both methods** in the same script!

**Important:**

- String replacement (`${...}`) happens **BEFORE** script execution
- Environment variables are available **DURING** script execution

---

## Available Macros

### Configuration & Path Macros

#### ${CONF_FILE_DIRECTORY}

Directory containing the Netloy configuration file.

**Example:** `/home/user/myproject/Deploy`

**Usage:**

```
AppLicenseFile = ${CONF_FILE_DIRECTORY}/LICENSE.txt
```

---

#### ${PUBLISH_OUTPUT_DIRECTORY}

Directory containing published application binaries. This macro is set during the publish phase and points to where `dotnet publish` outputs your compiled application.

**Note:** Only available in `DotnetPostPublish` scripts and after publish completes.

**Example:** `/tmp/netloy/MyApp/linux-x64/publish`

**Usage in bash script:**

```
#!/bin/bash
cp -r ./assets/* ${PUBLISH_OUTPUT_DIRECTORY}/
```

---

### Application Information Macros

#### ${APP_BASE_NAME}

The base name of the main executable file without extension or path.

**Source:** `AppBaseName` in configuration file

**Example:** `MyApp`

---

#### ${APP_FRIENDLY_NAME}

Human-readable application name displayed to users in installers, shortcuts, and desktop environments.

**Source:** `AppFriendlyName` in configuration file

**Example:** `My Awesome Application`

---

#### ${APP_ID}

Unique application identifier in reverse DNS format.

**Source:** `AppId` in configuration file

**Example:** `com.example.myapp`

---

#### ${APP_SHORT_SUMMARY}

Brief one-line description of the application used in package metadata and software centers.

**Source:** `AppShortSummary` in configuration file

**Example:** `A powerful tool for image editing`

---

#### ${APP_LICENSE_ID}

Application license identifier in SPDX format.

**Source:** `AppLicenseId` in configuration file

**Example:** `MIT`, `GPL-3.0-or-later`, `Apache-2.0`

---

#### ${APP_EXEC_NAME}

Main executable filename with platform-specific extension.

**Automatically determined** from `AppBaseName` and target runtime.

**Examples:**

- Windows: `MyApp.exe`
- Linux/macOS: `MyApp`

---

#### ${APP_VERSION}

The application version number without the release.

**Source:** Parsed from `AppVersionRelease` in configuration file, or overridden via `--app-version`

**Example:** If `AppVersionRelease = 1.2.3[2]`, then `${APP_VERSION} = 1.2.3`

---

#### ${PACKAGE_RELEASE}

The package release/revision number.

**Source:** Parsed from `AppVersionRelease` in configuration file

**Example:** If `AppVersionRelease = 1.2.3[2]`, then `${PACKAGE_RELEASE} = 2`

---

### Publisher Information Macros

#### ${PUBLISHER_NAME}

Name of the publisher, company, or creator.

**Source:** `PublisherName` in configuration file

**Example:** `Acme Corporation`

---

#### ${PUBLISHER_ID}

Publisher identifier in reverse DNS format. If not specified in configuration, defaults to parent domain from `AppId`.

**Source:** `PublisherId` in configuration file (or derived from `AppId`)

**Example:** `com.example`

---

#### ${PUBLISHER_COPYRIGHT}

Copyright statement for the application.

**Source:** `PublisherCopyright` in configuration file

**Example:** `Copyright © 2025 Acme Corporation`

---

#### ${PUBLISHER_LINK_NAME}

Display name for publisher's website link shown in installers and menus.

**Source:** `PublisherLinkName` in configuration file

**Example:** `Visit Our Website`

---

#### ${PUBLISHER_LINK_URL}

URL to publisher's website or application homepage.

**Source:** `PublisherLinkUrl` in configuration file

**Example:** `https://example.com`

---

#### ${PUBLISHER_EMAIL}

Contact email address for the publisher. Required for some package formats like DEB.

**Source:** `PublisherEmail` in configuration file

**Example:** `contact@example.com`

---

### Desktop Integration Macros

#### ${DESKTOP_NODISPLAY}

Boolean value indicating if the application should be hidden in desktop menus and launchers.

**Source:** `DesktopNoDisplay` in configuration file

**Values:** `true`, `false`

---

#### ${DESKTOP_INTEGRATE}

Boolean value indicating if desktop integration should be enabled (inverse of `DesktopNoDisplay`).

**Automatically calculated** as opposite of `DesktopNoDisplay`

**Values:** `true`, `false`

---

#### ${DESKTOP_TERMINAL}

Boolean value indicating if the application requires a terminal to run.

**Source:** `DesktopTerminal` in configuration file

**Values:** `true`, `false`

---

#### ${PRIME_CATEGORY}

Primary application category. Automatically converted to platform-specific format:

- **Linux:** `Development`, `Graphics`, `Office`, `Utility`, `Game`, etc.
- **macOS:** `public.app-category.developer-tools`, etc.

**Source:** `PrimeCategory` in configuration file

**Example:** `Development`

---

#### ${INSTALL_EXEC}

Installation path for executable (Linux packages only). This macro is populated during Linux package builds.

**Only available for:** DEB, RPM, AppImage, Flatpak, Pacman

**Example:** `/usr/bin/myapp` or `/opt/myapp/bin/myapp`

**Usage in desktop file:**

```
Exec=${INSTALL_EXEC}
```

---

### Package Build Macros

#### ${PACKAGE_TYPE}

Type of package being built.

**Source:** `--package-type` or `-t` argument

**Values:** `exe`, `msi`, `app`, `dmg`, `appimage`, `deb`, `rpm`, `flatpak`, `pacman`, `portable`

---

#### ${PACKAGE_ARCH}

Target runtime identifier for the package.

**Source:** `--runtime` or `-r` argument

**Examples:** `linux-x64`, `linux-arm64`, `win-x64`, `win-arm64`, `osx-x64`, `osx-arm64`

---

#### ${DOTNET_RUNTIME}

Description of the .NET runtime being used for the build.

**Automatically detected** from build environment

**Example:** `.NET 8.0.0`

---

### Icon & Resource Macros

#### ${PRIMARY_ICON_FILE_NAME}

Filename (without path) of the main icon file selected for the current package type.

**Automatically selected** based on package format:

- Windows (EXE/MSI): `.ico` file
- macOS (APP/DMG): `.icns` file
- Linux: `.svg` file or largest `.png` file

**Example:** `myapp.ico`, `myapp.256x256.png`

---

#### ${PRIMARY_ICON_FILE_PATH}

Absolute file path to the main icon file selected for the current package type.

**Automatically set** during build

**Example:** `/tmp/netloy/MyApp/icons/myapp.256x256.png`

---

### AppStream Metadata Macros (Linux)

#### ${APPSTREAM_DESCRIPTION_XML}

Application description formatted as AppStream XML markup. Automatically generated from `AppDescription` in configuration file.

**Used in:** AppStream metainfo files for Linux software centers

**Example:**

```
<description>
  <p>This is a comprehensive image editor.</p>
  <ul>
    <li>Advanced layer support</li>
    <li>Non-destructive editing</li>
  </ul>
</description>
```

---

#### ${APPSTREAM_CHANGELOG_XML}

Application changelog formatted as AppStream XML markup. Automatically parsed from `AppChangeFile`.

**Used in:** AppStream metainfo files

**Example:**

```
<releases>
  <release version="1.0.0" date="2025-01-15">
    <description>
      <ul>
        <li>Initial release</li>
        <li>Feature A added</li>
      </ul>
    </description>
  </release>
</releases>
```

---

## Usage Examples

### In Configuration File

```
DotnetPublishArgs = -p:Version=${APP_VERSION} -p:AssemblyName=${APP_BASE_NAME}
```

### In Desktop File

```
[Desktop Entry]
Type=Application
Version=1.5
Name=${APP_FRIENDLY_NAME}
Comment=${APP_SHORT_SUMMARY}
Exec=${INSTALL_EXEC}
Icon=${APP_ID}
Terminal=${DESKTOP_TERMINAL}
Categories=${PRIME_CATEGORY}
```

### In AppStream Metadata

```
<?xml version="1.0" encoding="UTF-8"?>
<component type="desktop-application">
  <id>${APP_ID}</id>
  <name>${APP_FRIENDLY_NAME}</name>
  <summary>${APP_SHORT_SUMMARY}</summary>
  <metadata_license>MIT</metadata_license>
  <project_license>${APP_LICENSE_ID}</project_license>

  ${APPSTREAM_DESCRIPTION_XML}

  <launchable type="desktop-id">${APP_ID}.desktop</launchable>
  <url type="homepage">${PUBLISHER_LINK_URL}</url>
  <developer_name>${PUBLISHER_NAME}</developer_name>

  ${APPSTREAM_CHANGELOG_XML}
</component>
```

### In macOS Info.plist

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleName</key>
    <string>${APP_FRIENDLY_NAME}</string>
    <key>CFBundleIdentifier</key>
    <string>${APP_ID}</string>
    <key>CFBundleVersion</key>
    <string>${APP_VERSION}</string>
    <key>CFBundleExecutable</key>
    <string>${APP_BASE_NAME}</string>
    <key>NSHumanReadableCopyright</key>
    <string>${PUBLISHER_COPYRIGHT}</string>
</dict>
</plist>
```

### In Post-Publish Scripts

**Bash (Linux/macOS):**

```
#!/bin/bash
echo "Building ${APP_FRIENDLY_NAME} v${APP_VERSION}"
cp -r ./assets/* "${PUBLISH_OUTPUT_DIRECTORY}/"
echo "${APP_VERSION}" > "${PUBLISH_OUTPUT_DIRECTORY}/version.txt"
```

**Batch (Windows):**

```
@echo off
echo Building %APP_FRIENDLY_NAME% v%APP_VERSION%
xcopy /E /I /Y .\assets\* "%PUBLISH_OUTPUT_DIRECTORY%\"
echo %APP_VERSION% > "%PUBLISH_OUTPUT_DIRECTORY%\version.txt"
```

---

## Viewing All Available Macros

To see a complete list of all available macros with their current values:

```
netloy --help macro --verbose
```

---

## See Also

- [Configuration Reference](Configuration-Reference) - Configuration options that populate macros
- [Post-Publish Scripts](Post-Publish-Scripts) - Using macros in custom build scripts
- [Desktop Integration](Desktop-Integration) - Creating .desktop and metadata files with macros
