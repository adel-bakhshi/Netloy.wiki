# Getting Started with Netloy

This guide will walk you through creating your first package with Netloy in just a few minutes.

## Prerequisites

Before you begin, ensure you have:

- **.NET 8.0 SDK or later** - [Download here](https://dotnet.microsoft.com/download)
- A .NET project you want to package (or pre-built binaries for non-.NET projects)
- Basic familiarity with command-line tools

### Platform-Specific Requirements

Depending on which package types you want to build, you may need additional tools:

- **Windows EXE**: [Inno Setup](https://jrsoftware.org/isinfo.php) - Must be installed manually and added to your system PATH
- **Windows MSI**: WiX Toolset v3 (automatically downloaded by Netloy)
- **Linux packages**: Native Linux environment or WSL2
- **macOS packages**: macOS system with Xcode Command Line Tools

> **Note:** For Windows EXE packages, make sure Inno Setup's `ISCC.exe` is accessible from your PATH environment variable.

---

## Installation

### Install Netloy as a Global Tool

```
dotnet tool install --global Netloy
```

### Verify Installation

```
netloy --version
```

You should see the version number displayed.

### Update Netloy

To update to the latest version:

```
dotnet tool update --global Netloy
```

---

## Creating Your First Configuration

### Step 1: Navigate to Your Project

Open a terminal and navigate to your project directory:

```
cd /path/to/your/project
```

### Step 2: Generate a Configuration File

Create a new `.netloy` configuration file:

```
netloy --new conf --output-path Deploy/MyApp.netloy
```

This generates a file at the specified path with default settings and comprehensive comments explaining each option.

> **Tip:** If you omit `--output-path`, the file will be created in the current directory with a default name.

### Step 3: Generate All Deployment Files at Once (Optional)

If you want to create all deployment-related files (configuration, desktop file, AppStream metadata, macOS Info.plist, and entitlements) in one command:

```
netloy --new all --output-path Deploy/MyApp
```

This will create:

- `MyApp.netloy` - Main configuration file
- `MyApp.desktop` - Linux desktop integration file
- `MyApp.metainfo.xml` - AppStream metadata for Linux software centers
- `MyApp.plist` - macOS Info.plist template
- `MyApp.entitlements` - macOS entitlements file

You can also create these files individually:

```
netloy --new desktop --output-path Deploy/MyApp.desktop
netloy --new metainfo --output-path Deploy/MyApp.metainfo.xml
netloy --new plist --output-path Deploy/MyApp.plist
netloy --new entitlements --output-path Deploy/MyApp.entitlements
```

### Step 4: Edit the Configuration

Open the generated `.netloy` file in your favorite text editor and customize the following required fields:

```
# App Preamble
AppBaseName = MyApp
AppFriendlyName = My Awesome Application
AppId = com.example.myapp
AppVersionRelease = 1.0.0[1]
AppShortSummary = A brief one-line description
AppDescription = """
A longer description of your application.
You can use multiple paragraphs here.
"""
AppLicenseId = MIT

# Publisher
PublisherName = Your Name or Company
PublisherCopyright = Copyright © 2025 Your Name
PublisherLinkUrl = https://yourwebsite.com
PublisherEmail = contact@example.com

# Desktop Integration
IconFiles = """
Deploy/icons/app-icon.1024x1024.png
Deploy/icons/app-icon.svg
Deploy/icons/app-icon.ico
Deploy/icons/app-icon.icns
"""
AutoGenerateIcons = true

# .NET Publish
DotnetProjectPath = ./MyApp.csproj
DotnetPublishArgs = -p:Version=${APP_VERSION} --self-contained true

# Output
PackageName = myapp
OutputDirectory = ./output
```

> **Tip:** Use `netloy --help conf --verbose` to see detailed explanations of all configuration options.

---

## Building Your First Package

### Windows Installer (MSI)

```
netloy -t msi -r win-x64 --config-path Deploy/MyApp.netloy
```

### Linux DEB Package

```
netloy -t deb -r linux-x64 --config-path Deploy/MyApp.netloy
```

### macOS DMG

```
netloy -t dmg -r osx-arm64 --config-path Deploy/MyApp.netloy
```

### Build Options Explained

- `-t` or `--package-type`: The type of package to build (`exe`, `msi`, `deb`, `rpm`, `appimage`, `flatpak`, `pacman`, `app`, `dmg`, `portable`)
- `-r` or `--runtime`: Target runtime identifier (e.g., `win-x64`, `linux-x64`, `osx-arm64`)
- `--config-path`: Path to your `.netloy` configuration file

### Common Runtime Identifiers

| Platform | Architecture | Runtime ID    |
| -------- | ------------ | ------------- |
| Windows  | x64          | `win-x64`     |
| Windows  | x86          | `win-x86`     |
| Windows  | ARM64        | `win-arm64`   |
| Linux    | x64          | `linux-x64`   |
| Linux    | ARM64        | `linux-arm64` |
| Linux    | ARM32        | `linux-arm`   |
| macOS    | x64 (Intel)  | `osx-x64`     |
| macOS    | ARM64 (M1+)  | `osx-arm64`   |

---

## Finding Your Package

After a successful build, your package will be saved to the directory specified in `OutputDirectory` in your configuration file, or the directory specified via the `-o` flag.

**Default location:** `./output/`

The output filename follows this pattern:

```
<PackageName>-<Version>-<Release>-<Runtime>.<Extension>
```

**Example:**

```
myapp-1.0.0-1-win-x64.msi
myapp-1.0.0-1-linux-x64.deb
myapp-1.0.0-1-osx-arm64.dmg
```

---

## Additional Build Options

### Verbose Output

See detailed build information:

```
netloy -t msi -r win-x64 --config-path Deploy/MyApp.netloy --verbose
```

### Custom Version

Override the version specified in the configuration:

```
netloy -t deb -r linux-x64 --app-version 2.1.0 --config-path Deploy/MyApp.netloy
```

### Skip Confirmation Prompts

Automatically accept all prompts (useful for CI/CD):

```
netloy -t rpm -r linux-x64 --skip-all --config-path Deploy/MyApp.netloy
```

### Clean Build Artifacts

Remove temporary build files after packaging:

```
netloy -t appimage -r linux-x64 --clean --config-path Deploy/MyApp.netloy
```

---

## Using Netloy with Non-.NET Projects

**Netloy is not limited to .NET projects!** You can use it to package applications built with any technology (Python, Go, Rust, Electron, Node.js, Java, C++, etc.) by providing pre-built binaries.

### Using --binary-path

Use the `--binary-path` argument to point Netloy to a directory containing your pre-built application files:

```
netloy -t <package-type> -r <runtime> --binary-path /path/to/your/binaries --config-path Deploy/MyApp.netloy
```

**Requirements:**

- `--binary-path` **must point to a directory** (not a single file)
- The directory should contain all necessary application files
- Your `.netloy` configuration defines the package metadata (name, version, icons, desktop integration, etc.)

**How it works:**

1. Netloy copies all files from the specified directory to its internal build directory
2. Package metadata from your `.netloy` configuration is applied
3. The final package is created according to the specified package type

### Configuration for Non-.NET Projects

When using `--binary-path`, leave `DotnetProjectPath` **completely empty** in your `.netloy` configuration:

```
# Leave empty to disable .NET build when using --binary-path
DotnetProjectPath =

# Rest of your configuration
AppBaseName = MyApp
AppFriendlyName = My Application
AppId = com.example.myapp
# ... other settings
```

> **Important:** `DotnetProjectPath` must be left **empty** (not set to `NONE` or any other value).

---

### Example: Python Application

Package a Python application built with PyInstaller:

```
# Build your Python app with PyInstaller
pyinstaller --onedir myapp.py

# Package it with Netloy for Linux
netloy -t deb -r linux-x64 --binary-path ./dist/myapp --config-path Deploy/MyApp.netloy

# Package for Windows
netloy -t msi -r win-x64 --binary-path ./dist/myapp --config-path Deploy/MyApp.netloy
```

---

### Example: Electron Application

Package an Electron application:

```
# Build your Electron app
npm run build

# Package for Linux
netloy -t appimage -r linux-x64 --binary-path ./build/linux-unpacked --config-path Deploy/MyApp.netloy

# Package for Windows
netloy -t exe -r win-x64 --binary-path ./build/win-unpacked --config-path Deploy/MyApp.netloy

# Package for macOS
netloy -t dmg -r osx-arm64 --binary-path ./build/mac-arm64 --config-path Deploy/MyApp.netloy
```

---

### Example: Go Application

Package a compiled Go application:

```
# Build your Go app
go build -o myapp

# Create a directory with your binary
mkdir -p dist/myapp
cp myapp dist/myapp/

# Package it
netloy -t rpm -r linux-x64 --binary-path ./dist/myapp --config-path Deploy/MyApp.netloy
```

> **Note:** These examples demonstrate the `--binary-path` approach. The exact build output paths may vary depending on your build tools and configuration.

---

## Getting Help

### Command-Line Help

```
# General help
netloy --help

# Configuration file options
netloy --help conf --verbose

# Macro system reference
netloy --help macro --verbose
```

### Upgrade Configuration File

If you're upgrading from an older version of Netloy and your configuration file is outdated:

```
netloy --upgrade-config --config-path Deploy/MyApp.netloy
```

This will update your configuration file to the latest format while preserving your custom settings. A backup of the original file will be created automatically.

---

## Next Steps

Now that you've created your first package, explore these topics:

- **[Configuration Reference](Configuration-Reference)** - Learn about all available configuration options
- **[Macro System](Macro-System)** - Use dynamic variables like `${APP_VERSION}` in your configuration
- **[Icon Management](Icon-Management)** - Set up icons and enable auto-generation
- **[Post-Publish Scripts](Post-Publish-Scripts)** - Automate custom build steps
- **[Building Without dotnet publish](Building-Without-Dotnet-Publish)** - Detailed guide for non-.NET applications
- **[Package-Specific Guides](Package-Types)** - Deep dive into each package format

---

## Common Issues

### "No .netloy configuration file found"

Make sure you're running the command from the directory containing your `.netloy` file, or specify the full path with `--config-path`.

### "Project file not found"

Verify that `DotnetProjectPath` in your configuration points to the correct `.csproj` file, or leave it **empty** if you're using `--binary-path` for non-.NET projects.

### "Icon file not found"

Ensure all paths in `IconFiles` are correct and relative to the configuration file location.

### "ISCC.exe not found" (Windows EXE)

Inno Setup must be installed and added to your system PATH. Download it from [jrsoftware.org/isinfo.php](https://jrsoftware.org/isinfo.php) and ensure the installation directory is in your PATH environment variable.

For more troubleshooting tips, see the [Troubleshooting](Troubleshooting) page.
