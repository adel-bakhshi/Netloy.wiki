# Command-Line Reference

Complete reference for all Netloy command-line arguments and options.

---

## Basic Syntax

```
netloy [OPTIONS]
```

---

## Quick Examples

```
# Create new configuration file
netloy --new conf

# Build Linux DEB package
netloy -t deb -r linux-x64

# Build Windows MSI installer
netloy -t msi -r win-x64 -v 1.0.0

# Build macOS DMG with code signing
netloy -t dmg -r osx-arm64 --signing-identity "Developer ID Application"

# Skip all prompts (for CI/CD)
netloy -t rpm -r linux-x64 -y --clean

# Display help
netloy --help

# Display version
netloy --version
```

---

## Package Options

### `-t, --package-type <TYPE>` (Required for build)

Specifies the package type to build.

**Valid values:**

- `exe` - Windows executable installer (Inno Setup)
- `msi` - Windows Installer package
- `app` - macOS application bundle
- `dmg` - macOS disk image
- `appimage` - Linux AppImage
- `deb` - Debian/Ubuntu package
- `rpm` - Red Hat/Fedora package
- `flatpak` - Flatpak package
- `pacman` - Arch Linux package
- `portable` - Compressed archive (ZIP/TAR.GZ)

**Example:**

```
netloy -t deb -r linux-x64
```

---

### `-r, --runtime <RID>` (Required for build)

Target runtime identifier.

**Valid values:**

- `linux-x64` - Linux 64-bit
- `linux-arm64` - Linux ARM 64-bit
- `linux-arm` - Linux ARM 32-bit
- `win-x64` - Windows 64-bit
- `win-x86` - Windows 32-bit
- `win-arm64` - Windows ARM 64-bit
- `osx-x64` - macOS Intel
- `osx-arm64` - macOS Apple Silicon

**Example:**

```
netloy -t app -r osx-arm64
```

**Note:** ARM builds may have limitations on certain package types (AppImage, Flatpak).

---

### `-f, --framework <TYPE>`

Target framework type (default: `netcore`).

**Valid values:**

- `netcore` - .NET Core and .NET 5+ projects (default)
- `netframework` - .NET Framework projects (Windows only: exe, msi, portable)

**Example:**

```
netloy -t exe -r win-x64 -f netframework
```

**Note:** .NET Framework is only supported on Windows for `exe`, `msi`, and `portable` package types.

---

### `-o, --output-path <PATH>`

Custom output package name or path.

**Example:**

```
netloy -t deb -r linux-x64 -o MyCustomApp
```

---

### `-v, --app-version <VERSION>`

Application version (must be in semantic version format).

**Format:** `MAJOR.MINOR.PATCH` (e.g., `1.2.3`)

**Example:**

```
netloy -t rpm -r linux-x64 -v 2.5.1
```

**Note:** Version overrides the value in configuration file if specified.

---

## Project Options

### `-p, --project-path <PATH>`

Path to the project directory containing `.csproj` file.

If not specified, uses `DotnetProjectPath` from configuration file.

**Example:**

```
netloy -t deb -r linux-x64 -p /path/to/project
```

---

### `-c, --publish-config <CONFIG>`

Build configuration (default: `Release`).

**Valid values:**

- `Release` (default)
- `Debug`

**Example:**

```
netloy -t deb -r linux-x64 -c Debug
```

---

### `-b, --binary-path <PATH>`

Directory containing pre-built binaries.

When specified, Netloy skips the `dotnet publish` step and uses existing binaries. Useful for:

- Custom build processes
- Cross-compilation scenarios
- Unsupported RIDs (e.g., `linux-x86`)
- Binaries built with specific optimization flags

**Example:**

```
netloy -t deb -r linux-x64 -b /path/to/binaries
```

**Important:**

- The directory must exist and contain compiled files
- Netloy validates that files are present in the directory

---

### `--config-path <PATH>`

Path to Netloy configuration file (`.netloy` file).

**Default:** Looks for `*.netloy` file in current directory

**Example:**

```
netloy -t deb -r linux-x64 --config-path /path/to/custom.netloy
```

---

### `--clean`

Clean the project before building and remove Netloy-generated files.

This will:

- Run `dotnet clean` on the project
- Remove temporary directories created by Netloy
- Clean up previous build artifacts

**Example:**

```
netloy -t deb -r linux-x64 --clean
```

---

## Configuration Options

### `-n, --new <TYPE>`

Create new configuration file(s).

**Valid values:**

- `all` - Create all configuration files
- `conf` - Main Netloy configuration file (`.netloy`)
- `desktop` - Linux desktop entry file (`.desktop`)
- `meta` - AppStream metadata file (`.xml`)
- `plist` - macOS property list file (`Info.plist`)
- `entitle` - macOS entitlements file (`.entitlements`)

**Examples:**

```
# Create main configuration file
netloy --new conf

# Create all files
netloy --new all

# Create desktop entry
netloy --new desktop

# Create macOS Info.plist
netloy --new plist

# Create macOS entitlements
netloy --new entitle

# Create AppStream metadata
netloy --new meta
```

**Note:** Use `--verbose` to see detailed content of created files.

---

### `--upgrade-config`

Upgrade existing configuration file to the latest format.

Requires `--config-path` to be specified.

**Example:**

```
netloy --upgrade-config --config-path MyApp.netloy
```

**Use case:** When you update Netloy and want to migrate your old configuration to new format.

---

## Platform-Specific Options (macOS)

These options are **completely optional** and only used for code signing and notarization of macOS `app` and `dmg` packages.

**Important:** Netloy will ONLY perform signing/notarization if you provide these arguments. Without them, packages are built unsigned (suitable for development and testing).

---

### Signing and Notarization Behavior

Netloy supports three build modes for macOS packages:

| Arguments Provided        | Behavior                    | Use Case                |
| ------------------------- | --------------------------- | ----------------------- |
| None                      | Build unsigned package      | Development/testing     |
| `--signing-identity` only | Sign only (no notarization) | Testing signed builds   |
| All four arguments        | Sign and notarize           | Production distribution |

---

### `--signing-identity <IDENTITY>` (Optional)

macOS code signing identity for `app` and `dmg` packages.

**When to use:** Only if you want to sign your macOS package.

**Format:** Full identity name or Common Name from certificate

**Examples:**

```
# Build without signing (development)
netloy -t app -r osx-arm64

# Build with signing only
netloy -t app -r osx-arm64 \
  --signing-identity "Developer ID Application: Your Name (TEAM_ID)"

# Using short name
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application"
```

**To find your identity:**

```
security find-identity -v -p codesigning
```

**Note:** Providing only `--signing-identity` will sign the package but NOT notarize it.

---

### `--apple-id <EMAIL>` (Optional)

Apple ID email address for notarization.

**When to use:** Only if you want to notarize your macOS package (requires ALL four arguments).

**Example:**

```
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application" \
  --apple-id "dev@example.com" \
  --apple-team-id "ABC1234XYZ" \
  --apple-password "xxxx-xxxx-xxxx-xxxx"
```

---

### `--apple-team-id <ID>` (Optional)

Apple Developer Team ID (10-character string).

**When to use:** Only if you want to notarize your macOS package (requires ALL four arguments).

**Example:**

```
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application" \
  --apple-id "dev@example.com" \
  --apple-team-id "ABC1234XYZ" \
  --apple-password "xxxx-xxxx-xxxx-xxxx"
```

**To find your Team ID:** Visit [developer.apple.com/account](https://developer.apple.com/account)

---

### `--apple-password <PASSWORD>` (Optional)

App-specific password for Apple ID.

**When to use:** Only if you want to notarize your macOS package (requires ALL four arguments).

Generate at: [appleid.apple.com](https://appleid.apple.com)

**Example:**

```
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application" \
  --apple-id "dev@example.com" \
  --apple-team-id "ABC1234XYZ" \
  --apple-password "xxxx-xxxx-xxxx-xxxx"
```

---

### Complete Examples

**Development build (no signing):**

```
# Fastest - no code signing
netloy -t app -r osx-arm64
netloy -t dmg -r osx-arm64
```

**Signed build (no notarization):**

```
# Sign but don't notarize
netloy -t app -r osx-arm64 \
  --signing-identity "Developer ID Application"
```

**Production build (signed and notarized):**

```
# Full signing + notarization (all 4 arguments required)
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application: Your Name (ABC1234XYZ)" \
  --apple-id "developer@example.com" \
  --apple-team-id "ABC1234XYZ" \
  --apple-password "xxxx-xxxx-xxxx-xxxx"
```

**CI/CD with secrets:**

```
# Use environment variables for security
netloy -t dmg -r osx-arm64 \
  --signing-identity "$SIGNING_IDENTITY" \
  --apple-id "$APPLE_ID" \
  --apple-team-id "$APPLE_TEAM_ID" \
  --apple-password "$APPLE_PASSWORD" \
  -y
```

---

### Validation Rules

**Netloy validates these arguments as follows:**

✅ **Valid combinations:**

- No arguments → Unsigned build
- Only `--signing-identity` → Signed but not notarized
- All 4 arguments → Fully signed and notarized

❌ **Invalid combinations (will cause error):**

- Providing 2 or 3 arguments (partial notarization credentials)
- Example: `--signing-identity` + `--apple-id` but missing `--apple-team-id`

**Error message example:**

```
Error: Notarization requires ALL four arguments:
  --signing-identity, --apple-id, --apple-team-id, --apple-password
```

---

### Security Best Practices

- **Never commit** Apple credentials to version control
- Use environment variables or CI/CD secrets
- App-specific passwords are safer than main Apple ID password
- Revoke unused passwords at [appleid.apple.com](https://appleid.apple.com)

---

## Output Options

### `-l, --log-level <LEVEL>`

Logging level (default: `debug`).

**Valid values:**

- `debug` - Detailed debugging information (default)
- `info` - General information messages
- `success` - Success messages only
- `warning` - Warnings and errors
- `error` - Errors only

**Example:**

```
netloy -t deb -r linux-x64 -l info
```

---

### `--verbose`

Enable detailed output with additional information.

When used with `--help`, shows detailed help information.
When used with `--version`, shows runtime details.
When used with `--new`, shows file content preview.

**Examples:**

```
# Verbose build
netloy -t deb -r linux-x64 --verbose

# Detailed help
netloy --help --verbose

# Detailed version info
netloy --version --verbose

# Preview config file content
netloy --new conf --verbose
```

---

### `-y, --skip-all`

Skip all confirmation prompts.

Useful for CI/CD pipelines and automated builds.

**Example:**

```
netloy -t deb -r linux-x64 -y
```

**Use cases:**

- GitHub Actions workflows
- GitLab CI pipelines
- Automated build scripts
- Docker builds

---

## Information Options

### `-h, --help`

Display help message.

Use with `--verbose` for detailed information.

**Examples:**

```
# Basic help
netloy --help

# Detailed help with examples
netloy --help --verbose
```

**Note:** Cannot be combined with other options except `--verbose`.

---

### `--version`

Display version information.

Use with `--verbose` for detailed runtime information.

**Examples:**

```
# Basic version
netloy --version

# Detailed version with runtime info
netloy --version --verbose
```

**Verbose output includes:**

- Netloy version
- .NET version
- Operating system
- Architecture
- Runtime identifier
- License and project URL

---

## Complete Option Reference

| Short | Long                 | Type   | Default    | Description                             |
| ----- | -------------------- | ------ | ---------- | --------------------------------------- |
| `-t`  | `--package-type`     | string | required\* | Package type to build                   |
| `-r`  | `--runtime`          | string | required\* | Target runtime identifier               |
| `-f`  | `--framework`        | string | `netcore`  | Target framework type                   |
| `-y`  | `--skip-all`         | flag   | `false`    | Skip all confirmation prompts           |
| `-o`  | `--output-path`      | string | null       | Custom output package name/path         |
| `-l`  | `--log-level`        | string | `debug`    | Logging level                           |
|       | `--version`          | flag   | `false`    | Display version information             |
| `-h`  | `--help`             | flag   | `false`    | Display help message                    |
|       | `--verbose`          | flag   | `false`    | Enable detailed output                  |
| `-n`  | `--new`              | string | null       | Create new configuration file           |
| `-p`  | `--project-path`     | string | null       | Project directory path                  |
|       | `--upgrade-config`   | flag   | `false`    | Upgrade configuration to latest version |
| `-c`  | `--publish-config`   | string | `Release`  | Build configuration                     |
|       | `--clean`            | flag   | `false`    | Clean project before building           |
| `-v`  | `--app-version`      | string | null       | Application version                     |
|       | `--config-path`      | string | null       | Netloy configuration file path          |
| `-b`  | `--binary-path`      | string | null       | Pre-built binaries directory            |
|       | `--signing-identity` | string | null       | macOS code signing identity             |
|       | `--apple-id`         | string | null       | Apple ID for notarization               |
|       | `--apple-team-id`    | string | null       | Apple Developer Team ID                 |
|       | `--apple-password`   | string | null       | App-specific password for Apple ID      |

\*Required only when building packages (not required for `--help`, `--version`, `--new`, `--upgrade-config`)

---

## Common Use Cases

### Basic Package Build

```
netloy -t deb -r linux-x64
```

### Build with Custom Version

```
netloy -t msi -r win-x64 -v 2.1.0
```

### CI/CD Pipeline Build

```
netloy -t rpm -r linux-x64 -y --clean -l info
```

### Build from Pre-built Binaries

```
netloy -t appimage -r linux-x64 -b ./publish/linux-x64
```

### Multi-Architecture Build

```
# Build for x64
netloy -t deb -r linux-x64 -y

# Build for ARM64
netloy -t deb -r linux-arm64 -y

# Build for ARM32
netloy -t deb -r linux-arm -y
```

### macOS Build with Code Signing

```
netloy -t dmg -r osx-arm64 \
  --signing-identity "Developer ID Application" \
  --apple-id "dev@example.com" \
  --apple-team-id "ABC1234XYZ" \
  --apple-password "xxxx-xxxx-xxxx-xxxx"
```

### Debug Build with Verbose Output

```
netloy -t portable -r linux-x64 -c Debug --verbose
```

### Create All Configuration Files

```
netloy --new all --verbose
```

### Custom Project and Output Paths

```
netloy -t rpm -r linux-x64 \
  -p /home/user/projects/myapp \
  -o MyApp-Custom \
  --config-path /home/user/configs/myapp.netloy
```

---

## Argument Validation

Netloy performs validation on arguments:

**Conflicting arguments:**

- Cannot use `--help` or `--version` with other build options
- `--binary-path` must point to an existing directory with files
- `--app-version` must follow semantic versioning (MAJOR.MINOR.PATCH)
- `--publish-config` must be either `Release` or `Debug`
- `--upgrade-config` requires `--config-path`

**Path normalization:**

- All paths are normalized and converted to absolute paths
- Paths are validated for invalid characters
- Relative paths are resolved from current working directory

---

## Environment Notes

### Windows

- EXE requires Inno Setup (auto-downloaded if missing)
- MSI requires WiX Toolset v3 (auto-downloaded)
- .NET Framework builds only work on Windows

### Linux

- AppImage requires `appimagetool` to be installed manually
- Flatpak requires `flatpak-builder` installed
- Pacman packages must be built on Arch Linux
- Cross-architecture builds supported for most package types

### macOS

- APP and DMG can only be built on macOS
- Code signing requires valid Developer ID certificate
- Notarization requires Apple Developer account

---

## See Also

- [Getting Started](Getting-Started.md) - Quick start guide
- [Configuration Reference](Configuration-Reference.md) - Configuration file options
- [Package Types](Package-Types.md) - Supported package formats
- [Platform-Specific Guides](Platform-Specific-Guides.md) - Platform requirements
