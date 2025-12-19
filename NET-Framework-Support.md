# .NET Framework Support

Netloy supports building packages for both modern .NET (Core/.NET 5+) and classic .NET Framework projects.

---

## Overview

.NET Framework is the original Windows-only implementation of .NET, released before .NET Core. While modern .NET (Core/.NET 5+) is cross-platform and recommended for new projects, many existing applications still use .NET Framework.

Netloy can package .NET Framework applications, but with platform-specific limitations.

---

## Platform Limitations

**.NET Framework is Windows-only:**

- Can ONLY be built on Windows
- Can ONLY target Windows runtimes
- Cannot create Linux or macOS packages

**Supported package types:**

- `exe` - Windows executable installer (Inno Setup)
- `msi` - Windows Installer package
- `portable` - Windows portable archive (ZIP)

**Unsupported package types:**

- All Linux packages (`deb`, `rpm`, `appimage`, `flatpak`, `pacman`)
- All macOS packages (`app`, `dmg`)

---

## How to Use

Specify framework type with `-f netframework` or `--framework netframework`:

```
# Build EXE installer for .NET Framework
netloy -t exe -r win-x64 -f netframework

# Build MSI installer for .NET Framework (32-bit)
netloy -t msi -r win-x86 -f netframework

# Build portable ZIP for .NET Framework
netloy -t portable -r win-x64 -f netframework
```

**Default behavior:**
If you don't specify `-f`, Netloy defaults to `netcore` (modern .NET).

---

## Requirements

**Build machine:**

- Must be running Windows
- Must have .NET Framework SDK or MSBuild installed
- Visual Studio or Build Tools recommended

**Project requirements:**

- `.csproj` file targeting .NET Framework (e.g., `net48`, `net472`, `net461`)
- Project must be compatible with `dotnet publish` or MSBuild

**Supported .NET Framework versions:**

- .NET Framework 4.8
- .NET Framework 4.7.2
- .NET Framework 4.6.1
- Other versions supported by your MSBuild/SDK

---

## Examples

### Basic .NET Framework build

```
# Windows 64-bit EXE
netloy -t exe -r win-x64 -f netframework

# Windows 32-bit MSI
netloy -t msi -r win-x86 -f netframework
```

### With custom version and output

```
netloy -t exe -r win-x64 -f netframework -v 2.5.0 -o MyLegacyApp
```

### CI/CD build

```
netloy -t msi -r win-x64 -f netframework -y --clean -l info
```

---

## Common Use Cases

**Legacy Windows desktop applications:**

```
netloy -t exe -r win-x64 -f netframework
```

**Enterprise MSI deployment:**

```
netloy -t msi -r win-x64 -f netframework
```

**Portable version without installation:**

```
netloy -t portable -r win-x64 -f netframework
```

**32-bit support for older Windows:**

```
netloy -t exe -r win-x86 -f netframework
```

---

## Differences from .NET Core

| Feature          | .NET Framework     | .NET Core/.NET 5+     |
| ---------------- | ------------------ | --------------------- |
| Platform support | Windows only       | Windows, Linux, macOS |
| Package types    | exe, msi, portable | All package types     |
| Build machine    | Windows only       | Any platform          |
| Modern features  | Limited            | Full support          |
| Recommended for  | Legacy apps        | New projects          |

---

## Troubleshooting

**Error: "Package type 'deb' is not supported for .NET Framework"**

- .NET Framework only supports Windows package types
- Use `-t exe`, `-t msi`, or `-t portable`

**Error: ".NET Framework projects must be built on Windows"**

- You're trying to build on Linux or macOS
- .NET Framework requires Windows build machine

**Error: "Cannot find .NET Framework SDK"**

- Install Visual Studio or .NET Framework Developer Pack
- Ensure MSBuild is available in PATH

---

## Migration to Modern .NET

If possible, consider migrating to modern .NET (Core/.NET 5+) for:

- Cross-platform support
- Better performance
- Long-term support
- Access to all package types

**Migration resources:**

- [Microsoft .NET Upgrade Assistant](https://dotnet.microsoft.com/platform/upgrade-assistant)
- [Porting from .NET Framework to .NET](https://learn.microsoft.com/en-us/dotnet/core/porting/)

---

## See Also

- [Package Types](Package-Types.md) - All supported package formats
- [Command-Line Reference](Command-Line-Reference.md) - Complete argument list
- [Getting Started](Getting-Started.md) - Quick start guide
