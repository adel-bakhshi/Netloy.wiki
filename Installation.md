# Installation

## Prerequisites

- .NET SDK 8.0 or later

## Install as Global Tool (Recommended)

```
dotnet tool install --global Netloy
```

## Update Netloy

```
dotnet tool update --global Netloy
```

## Uninstall Netloy

```
dotnet tool uninstall --global Netloy
```

## Verify Installation

```
netloy --version
```

## Platform-Specific Dependencies

### Windows

- Inno Setup (for EXE packages)
- WiX Toolset v3 (automatically downloaded for MSI)

### Linux

- Standard build tools
- flatpak-builder (for Flatpak)
- rpm-build (for RPM)

### macOS

- Xcode Command Line Tools
