# Configuration File Basics

The `.netloy` configuration file is the heart of your packaging setup. It defines all the metadata, build settings, and package-specific options needed to create installers for multiple platforms.

## Creating a Configuration File

Generate a new configuration file with default values and comprehensive comments:

```
netloy --new conf --output-path Deploy/MyApp.netloy
```

This creates a template file with all available options documented inline.

---

## File Structure

The `.netloy` file uses a simple **key-value** format:

```
# Comments start with #
AppBaseName = MyApp
AppFriendlyName = My Awesome Application
AppId = com.example.myapp
```

### Single-Line Values

Most configuration options use single-line values:

```
AppBaseName = MyApp
AppVersion = 1.0.0
PublisherName = Acme Corporation
```

### Multi-Line Values

For longer content like descriptions or lists, use triple quotes (`"""`):

```
AppDescription = """
This is a comprehensive application for professionals.

Features include:
- Feature A
- Feature B
- Feature C
"""
```

Multi-line values can also be used for lists:

```
IconFiles = """
Deploy/icons/app-icon.16x16.png
Deploy/icons/app-icon.32x32.png
Deploy/icons/app-icon.svg
Deploy/icons/app-icon.ico
"""
```

---

## File Paths

All file paths in the configuration are **relative to the configuration file location** unless they are absolute paths.

**Example:**

If your configuration file is at:

```
/home/user/myproject/Deploy/MyApp.netloy
```

And you specify:

```
DotnetProjectPath = ../src/MyApp.csproj
```

Netloy will look for:

```
/home/user/myproject/src/MyApp.csproj
```

---

## Using Macros

Configuration values support [macros](Macro-System) for dynamic content:

```
DotnetPublishArgs = -p:Version=${APP_VERSION} --self-contained true
```

Macros are replaced with actual values during the build process.

---

## Configuration Sections

The configuration file is organized into logical sections:

### App Preamble

Basic application information:

```
AppBaseName = MyApp
AppFriendlyName = My Awesome Application
AppId = com.example.myapp
AppVersionRelease = 1.0.0[1]
AppShortSummary = A brief description
AppDescription = """
Longer description here
"""
AppLicenseId = MIT
```

### Publisher

Information about the developer or company:

```
PublisherName = Acme Corporation
PublisherId = com.example
PublisherCopyright = Copyright © 2025 Acme Corporation
PublisherLinkUrl = https://example.com
PublisherEmail = contact@example.com
```

### Desktop Integration

Desktop shortcuts and file associations:

```
DesktopNoDisplay = false
DesktopTerminal = false
DesktopFile = Deploy/MyApp.desktop
StartCommand = myapp
PrimeCategory = Development
MetaFile = Deploy/MyApp.metainfo.xml
```

### Icons

Application icon files:

```
IconFiles = """
Deploy/icons/app-icon.svg
Deploy/icons/app-icon.ico
Deploy/icons/app-icon.icns
"""
AutoGenerateIcons = true
```

### .NET Publish

Build settings for .NET projects:

```
DotnetProjectPath = ./src/MyApp/MyApp.csproj
DotnetPublishArgs = -p:Version=${APP_VERSION} --self-contained true
DotnetPostPublish = ./scripts/post-build.sh
DotnetPostPublishOnWindows = scripts\post-build.bat
```

For non-.NET projects, leave `DotnetProjectPath` empty and use `--binary-path`:

```
DotnetProjectPath =
```

### Package Output

Output directory and naming:

```
PackageName = myapp
OutputDirectory = ./output
```

### Platform-Specific Options

Additional settings for specific package types (Flatpak, RPM, DEB, Windows, macOS, etc.). See [Configuration Reference](Configuration-Reference) for details.

---

## Minimal Example

Here's a minimal working configuration:

```
# App Preamble
AppBaseName = MyApp
AppFriendlyName = My Application
AppId = com.example.myapp
AppVersionRelease = 1.0.0
AppShortSummary = A simple application
AppLicenseId = MIT

# Publisher
PublisherName = Your Name
PublisherCopyright = Copyright © 2025 Your Name
PublisherEmail = you@example.com

# Icons
IconFiles = Deploy/app-icon.svg; Deploy/app-icon.ico; Deploy/app-icon.icns
AutoGenerateIcons = true

# .NET Publish
DotnetProjectPath = ./MyApp.csproj
DotnetPublishArgs = --self-contained true

# Output
OutputDirectory = ./output
```

---

## Complete Example

For a comprehensive example with all options documented, generate a new configuration file:

```
netloy --new conf --output-path MyApp.netloy
```

Or see a real-world example in the Netloy repository.

---

## Validating Your Configuration

To check if your configuration file is valid:

```
netloy -t portable -r linux-x64 --config-path MyApp.netloy --dry-run
```

This performs all validation checks without actually building the package.

---

## Upgrading Configuration Files

If you're upgrading from an older version of Netloy and your configuration format has changed:

```
netloy --upgrade-config --config-path MyApp.netloy
```

This updates your configuration to the latest format while preserving your settings. A backup is created automatically.

---

## Comments and Documentation

Use `#` for comments in your configuration file:

```
# This is a comment
AppBaseName = MyApp  # Inline comments are also supported
```

Comments are ignored by Netloy and won't affect your build.

---

## Case Sensitivity

**Important:** Configuration keys are **case-sensitive**. Use the exact casing shown in the documentation:

```
# Correct
AppBaseName = MyApp

# Wrong - will not be recognized
appbasename = MyApp
APPBASENAME = MyApp
```

---

## Next Steps

- **[Configuration Reference](Configuration-Reference)** - Complete list of all configuration options
- **[Macro System](Macro-System)** - Using dynamic variables in configuration
- **[Getting Started](Getting-Started)** - Build your first package

---

## Getting Help

View configuration help directly in your terminal:

```
# Basic configuration help
netloy --help conf

# Detailed help with examples
netloy --help conf --verbose
```
