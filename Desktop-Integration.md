# Desktop Integration

Desktop integration ensures your application appears correctly in application menus, launchers, and system settings across different platforms. This involves creating platform-specific metadata files that describe your application to the operating system.

## Overview by Platform

### Linux

- **Desktop Entry** (`.desktop`) - Application launcher and menu entry
- **AppStream Metadata** (`.metainfo.xml`) - Software center information and screenshots

### macOS

- **Info.plist** - Application bundle metadata and configuration
- **Entitlements** (`.entitlements`) - Security permissions and capabilities (optional)

### Windows

Windows packages (EXE, MSI) handle desktop integration automatically through the installer. No separate files are needed.

---

## Linux Desktop Entry

The `.desktop` file is **required** for all Linux packages (DEB, RPM, AppImage, Flatpak, Pacman). It defines how your application appears in desktop menus and launchers.

### Creating a Desktop File

Generate a template desktop file:

```
netloy --new desktop --output-path Deploy/MyApp.desktop
```

This creates a file with all common fields and macro placeholders.

### Desktop File Structure

```
[Desktop Entry]
Type=Application
Name=${APP_FRIENDLY_NAME}
Icon=${APP_ID}
StartupWMClass=${APP_BASE_NAME}
Comment=${APP_SHORT_SUMMARY}
GenericName=${APP_FRIENDLY_NAME}
Exec=${INSTALL_EXEC}
TryExec=${INSTALL_EXEC}
NoDisplay=${DESKTOP_NODISPLAY}
Terminal=${DESKTOP_TERMINAL}
Categories=${PRIME_CATEGORY}
X-AppImage-Name=${APP_ID}
X-AppImage-Version=${APP_VERSION}
X-AppImage-Arch=${PACKAGE_ARCH}
MimeType=
Keywords=
```

### Required Fields

#### Exec

**Must** use the `${INSTALL_EXEC}` macro to reference the correct installation path:

```
Exec=${INSTALL_EXEC}
```

This macro expands to the actual executable path after installation (e.g., `/usr/bin/myapp`).

#### Icon

Should reference the application ID for proper icon lookup:

```
Icon=${APP_ID}
```

The desktop environment automatically finds the icon from `/usr/share/icons/hicolor/`.

#### Categories

Determines where your application appears in menus:

```
Categories=${PRIME_CATEGORY}
```

This macro expands to the appropriate freedesktop category (e.g., `Development`, `Graphics`, `Utility`).

### Optional Fields

#### MimeType

If your application can open specific file types, add MIME types:

```
MimeType=text/plain;text/x-python;application/x-shellscript;
```

Separate multiple types with semicolons and end with a semicolon.

#### Keywords

Improve searchability in application launchers:

```
Keywords=editor;text;code;programming;
```

### Desktop File Best Practices

1. **Always use `${INSTALL_EXEC}`** - Never hardcode paths
2. **Test NoDisplay and Terminal** - Set correctly based on your application type
3. **Use standard categories** - See [freedesktop.org categories](https://specifications.freedesktop.org/menu-spec/latest/apa.html)
4. **Keep it simple** - Only add fields you actually need

### Configuration Reference

```
DesktopFile = Deploy/MyApp.desktop
```

The desktop file **must** contain `Exec=${INSTALL_EXEC}` to work correctly.

---

## Linux AppStream Metadata

The `.metainfo.xml` file provides rich metadata for software centers like GNOME Software and KDE Discover. While optional, it's **highly recommended** for better discoverability.

### Creating a Metadata File

Generate a template metainfo file:

```
netloy --new meta --output-path Deploy/MyApp.metainfo.xml
```

### Metadata File Structure

```
<?xml version="1.0" encoding="UTF-8"?>
<!-- ${PUBLISHER_COPYRIGHT} -->
<component type="desktop-application">
  <metadata_license>CC0-1.0</metadata_license>

  <!-- All ${MACRO} placeholders will be replaced with actual values during build -->

  <!-- Basic metadata -->
  <id>${APP_ID}</id>
  <name>${APP_FRIENDLY_NAME}</name>
  <summary>${APP_SHORT_SUMMARY}</summary>

  <developer id="${PUBLISHER_ID}">
    <name>${PUBLISHER_NAME}</name>
  </developer>

  <url type="homepage">${PUBLISHER_LINK_URL}</url>
  <project_license>${APP_LICENSE_ID}</project_license>
  <content_rating type="oars-1.1"/>

  <!-- Launchable -->
  <launchable type="desktop-id">${APP_ID}.desktop</launchable>

  <!-- Description -->
  <description>
    <!-- See AppDescription in configuration -->
    ${APPSTREAM_DESCRIPTION_XML}
  </description>

  <!-- Categories -->
  <categories>
    <category>${PRIME_CATEGORY}</category>
  </categories>

  <!-- Releases -->
  <releases>
    <!-- See AppChangeFile in configuration -->
    ${APPSTREAM_CHANGELOG_XML}
  </releases>
</component>
```

### Key Metadata Elements

#### Description

The `${APPSTREAM_DESCRIPTION_XML}` macro automatically generates proper AppStream XML from your `AppDescription` configuration:

**Input in configuration:**

```
AppDescription = """
This is a comprehensive application.

Features:
- Feature A
- Feature B
"""
```

**Generated XML:**

```
<description>
  <p>This is a comprehensive application.</p>
  <ul>
    <li>Feature A</li>
    <li>Feature B</li>
  </ul>
</description>
```

#### Changelog

The `${APPSTREAM_CHANGELOG_XML}` macro generates release history from your `AppChangeFile`:

**Input in CHANGES file:**

```
+ Version 1.0.0 (2025-01-15)

- Initial release
- Feature A added
```

**Generated XML:**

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

### Adding Screenshots

Uncomment and customize the screenshots section:

```
<screenshots>
  <screenshot type="default">
    <image>https://example.com/screenshot1.png</image>
    <caption>Main window</caption>
  </screenshot>
  <screenshot>
    <image>https://example.com/screenshot2.png</image>
    <caption>Settings panel</caption>
  </screenshot>
</screenshots>
```

Screenshots must be hosted online (HTTPS URLs).

### Adding Keywords

Improve search discoverability:

```
<keywords>
  <keyword>editor</keyword>
  <keyword>text</keyword>
  <keyword>development</keyword>
</keywords>
```

### Metadata Best Practices

1. **Use CC0-1.0 for metadata_license** - Standard for AppStream files
2. **Provide at least one screenshot** - Significantly improves visibility
3. **Keep summary under 35 characters** - Displays better in software centers
4. **Include changelog** - Users appreciate knowing what changed
5. **Test with appstreamcli** - Validate your metadata:
   ```
   appstreamcli validate MyApp.metainfo.xml
   ```

### Configuration Reference

```
MetaFile = Deploy/MyApp.metainfo.xml
```

---

## macOS Info.plist

The `Info.plist` file is **required** for macOS application bundles (APP, DMG). It defines application metadata, permissions, and system integration.

### Creating a Plist File

Generate a template plist file:

```
netloy --new plist --output-path Deploy/Info.plist
```

### Info.plist Structure

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- Basic App Information -->
    <key>CFBundleName</key>
    <string>${APP_BASE_NAME}</string>

    <key>CFBundleDisplayName</key>
    <string>${APP_FRIENDLY_NAME}</string>

    <key>CFBundleIdentifier</key>
    <string>${APP_ID}</string>

    <key>CFBundleVersion</key>
    <string>${APP_VERSION}</string>

    <key>CFBundleShortVersionString</key>
    <string>${APP_VERSION}</string>

    <!-- Bundle Configuration -->
    <key>CFBundlePackageType</key>
    <string>APPL</string>

    <key>CFBundleExecutable</key>
    <string>${APP_EXEC_NAME}</string>

    <!-- App Icon -->
    <key>CFBundleIconFile</key>
    <string>${PRIMARY_ICON_FILE_NAME}</string>

    <!-- Copyright -->
    <key>NSHumanReadableCopyright</key>
    <string>${PUBLISHER_COPYRIGHT}</string>

    <!-- Category -->
    <key>LSApplicationCategoryType</key>
    <string>${PRIME_CATEGORY}</string>

    <!-- High Resolution Support -->
    <key>NSHighResolutionCapable</key>
    <true/>
</dict>
</plist>
```

### Essential Keys

#### CFBundleIdentifier

Unique identifier for your application:

```
<key>CFBundleIdentifier</key>
<string>${APP_ID}</string>
```

This should match your `AppId` configuration value.

#### CFBundleExecutable

Must use the `${APP_EXEC_NAME}` macro:

```
<key>CFBundleExecutable</key>
<string>${APP_EXEC_NAME}</string>
```

This automatically uses the correct executable name (without `.exe` extension).

#### LSApplicationCategoryType

The `${PRIME_CATEGORY}` macro automatically converts to macOS category format:

**Input:** `Development`
**Output:** `public.app-category.developer-tools`

### Adding Permissions

If your app needs system access, add usage descriptions:

```
<!-- Camera Access -->
<key>NSCameraUsageDescription</key>
<string>This app needs camera access for video recording</string>

<!-- Microphone Access -->
<key>NSMicrophoneUsageDescription</key>
<string>This app needs microphone access for audio recording</string>

<!-- File System Access -->
<key>NSDocumentsFolderUsageDescription</key>
<string>This app needs access to your Documents folder</string>
```

Without these descriptions, macOS will deny access even if the app has permission.

### File Associations

To handle specific file types:

```
<key>CFBundleDocumentTypes</key>
<array>
    <dict>
        <key>CFBundleTypeExtensions</key>
        <array>
            <string>txt</string>
            <string>md</string>
        </array>
        <key>CFBundleTypeName</key>
        <string>Text Document</string>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>LSHandlerRank</key>
        <string>Owner</string>
    </dict>
</array>
```

### Plist Best Practices

1. **Always include usage descriptions** - Required for privacy-sensitive features
2. **Use macros for dynamic values** - Never hardcode versions or names
3. **Test on real hardware** - Simulators don't catch all issues
4. **Enable high resolution support** - Set `NSHighResolutionCapable` to `true`
5. **Validate with plutil** - Check syntax:
   ```
   plutil -lint Info.plist
   ```

### Configuration Reference

```
MacOsInfoPlist = Deploy/Info.plist
```

This file **must** be provided by the user. It is **not** generated automatically during build.

---

## macOS Entitlements

The `.entitlements` file defines security permissions and capabilities for your macOS application. This is **optional** but recommended for applications that need system access or notarization.

### Creating an Entitlements File

Generate a template entitlements file:

```
netloy --new entitle --output-path Deploy/MyApp.entitlements
```

### Entitlements Structure

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- Network access -->
    <key>com.apple.security.network.client</key>
    <true/>

    <key>com.apple.security.network.server</key>
    <true/>

    <!-- File system access (user-selected read/write) -->
    <key>com.apple.security.files.user-selected.read-write</key>
    <true/>

    <!-- Allow JIT compilation (.NET runtime requirement) -->
    <key>com.apple.security.cs.allow-jit</key>
    <true/>

    <!-- Apple Events (fixes Console.app error) -->
    <key>com.apple.security.automation.apple-events</key>
    <true/>
</dict>
</plist>
```

### Common Entitlements for .NET Apps

#### JIT Compilation

**Required** for .NET applications:

```
<key>com.apple.security.cs.allow-jit</key>
<true/>
```

Without this, .NET runtime will fail to execute.

#### Network Access

For apps that connect to the internet:

```
<key>com.apple.security.network.client</key>
<true/>

<key>com.apple.security.network.server</key>
<true/>
```

#### File Access

For apps that need file system access:

```
<!-- User-selected files only (recommended) -->
<key>com.apple.security.files.user-selected.read-write</key>
<true/>

<!-- Or specific folders (more restrictive) -->
<key>com.apple.security.files.downloads.read-write</key>
<true/>
```

### Advanced Entitlements

For complex .NET applications, you may need:

```
<!-- Disable App Sandbox (not recommended for App Store) -->
<key>com.apple.security.app-sandbox</key>
<false/>

<!-- Allow unsigned executable memory (.NET runtime) -->
<key>com.apple.security.cs.allow-unsigned-executable-memory</key>
<true/>

<!-- Allow DYLD environment variables (.NET runtime) -->
<key>com.apple.security.cs.allow-dyld-environment-variables</key>
<true/>

<!-- Disable library validation (.NET runtime) -->
<key>com.apple.security.cs.disable-library-validation</key>
<true/>
```

**Warning:** These entitlements are **not allowed** for Mac App Store distribution. Only use them for direct distribution.

### Entitlements Best Practices

1. **Minimal permissions** - Only request what you actually need
2. **Always include JIT** - Required for .NET applications
3. **Test with hardened runtime** - Use `codesign --verify` after signing
4. **Document your requirements** - Help users understand permissions
5. **Validate before notarization** - Invalid entitlements cause notarization to fail

### Configuration Reference

```
MacOsEntitlements = Deploy/MyApp.entitlements
```

---

## Generating All Integration Files

Generate all integration files at once:

```
netloy --new all --output-path Deploy/MyApp
```

This creates:

- `MyApp.netloy` - Configuration file
- `MyApp.desktop` - Linux desktop entry
- `MyApp.metainfo.xml` - Linux AppStream metadata
- `MyApp.plist` - macOS Info.plist
- `MyApp.entitlements` - macOS entitlements

All files include macro placeholders that are automatically replaced during build.

---

## Platform-Specific Requirements Summary

### Linux (DEB, RPM, AppImage, Flatpak, Pacman)

- **Required:** `.desktop` file
- **Recommended:** `.metainfo.xml` file
- **Optional:** Nothing else needed

### macOS (APP, DMG)

- **Required:** `Info.plist` file
- **Recommended:** `.entitlements` file (for notarization)
- **Optional:** Nothing else needed

### Windows (EXE, MSI)

- **Required:** Nothing - handled automatically
- **Optional:** Nothing else needed

---

## Testing Integration Files

### Linux Desktop File

```
desktop-file-validate MyApp.desktop
```

### Linux AppStream Metadata

```
appstreamcli validate MyApp.metainfo.xml
```

### macOS Plist

```
plutil -lint Info.plist
```

### macOS Entitlements

```
plutil -lint MyApp.entitlements
```

---

## Common Issues

### Desktop file: "Exec command not found"

**Solution:** Ensure you're using `${INSTALL_EXEC}` macro, not a hardcoded path.

### AppStream validation fails

**Solution:** Check that all required fields are present and XML is well-formed.

### macOS app won't launch

**Solution:** Verify `CFBundleExecutable` matches your actual executable name (use `${APP_EXEC_NAME}` macro).

### Entitlements rejected during notarization

**Solution:** Remove App Sandbox disabling and library validation entitlements for notarization.

---

## See Also

- [Configuration Reference](Configuration-Reference) - `DesktopFile`, `MetaFile`, `MacOsInfoPlist`, `MacOsEntitlements`
- [Macro System](Macro-System) - All available macros for integration files
- [Icon Management](Icon-Management) - Preparing icons for desktop integration
- [Platform-Specific Guides](Platform-Specific-Guides) - Detailed packaging guides
