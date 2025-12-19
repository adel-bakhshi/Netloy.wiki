# Building Without dotnet publish

Netloy normally uses `dotnet publish` to build your .NET application. However, you can skip this step and provide pre-built binaries instead using the `--binary-path` argument.

This feature is especially useful for packaging applications written in **other languages** (C, C++, Rust, Go, Python, etc.) or using custom build systems.

---

## Overview

By default, Netloy automatically runs `dotnet publish` to compile your project. The `--binary-path` option allows you to:

- Use binaries you've already built
- Apply custom build configurations
- Support unsupported runtime identifiers
- Use binaries from other build systems
- **Package applications written in ANY language**

---

## When to Use Pre-built Binaries

### Cross-compilation for unsupported architectures

Some architectures aren't directly supported by `dotnet publish`:

```
# Build 32-bit Linux binary manually, then package it
dotnet publish -r linux-x86 -c Release --self-contained
netloy -t deb -r linux-x86 -b ./bin/Release/net8.0/linux-x86/publish
```

### Custom build process

If you have special build requirements:

```
# Your custom build script
dotnet publish -c Release \
  -p:PublishTrimmed=true \
  -p:TrimMode=full \
  -p:PublishReadyToRun=true

# Package the result
netloy -t appimage -r linux-x64 -b ./bin/Release/net8.0/linux-x64/publish
```

### Packaging non-.NET applications

**Netloy can package applications written in ANY language:**

```
# C/C++ application
make release
netloy -t deb -r linux-x64 -b ./build/release

# Rust application
cargo build --release
netloy -t rpm -r linux-x64 -b ./target/release

# Go application
go build -o ./dist
netloy -t appimage -r linux-x64 -b ./dist

# Python (PyInstaller)
pyinstaller --onefile app.py
netloy -t deb -r linux-x64 -b ./dist
```

### CI/CD optimization

Build once, package multiple times:

```
# Build step (runs once)
dotnet publish -r linux-x64 -c Release

# Package in different formats (reuse binaries)
netloy -t deb -r linux-x64 -b ./publish -y
netloy -t rpm -r linux-x64 -b ./publish -y
netloy -t appimage -r linux-x64 -b ./publish -y
```

### Using binaries from different build tools

If you build with MSBuild, Visual Studio, or other tools:

```
# Build with Visual Studio or MSBuild
msbuild /p:Configuration=Release /p:PublishDir=./output

# Package the output
netloy -t exe -r win-x64 -b ./output -f netframework
```

---

## How to Use

### Basic usage

```
netloy -t <package-type> -r <runtime> -b <path-to-binaries>
```

**Example:**

```
netloy -t deb -r linux-x64 -b /path/to/built/binaries
```

### Complete workflow

**Step 1: Build your application**

```
dotnet publish -r linux-x64 -c Release --self-contained -o ./publish
```

**Step 2: Package with Netloy**

```
netloy -t deb -r linux-x64 -b ./publish
```

---

## Requirements

**Binary path must:**

- Point to an existing directory
- Contain at least one file
- Include all necessary runtime files (if self-contained)
- Match the target runtime identifier

**Validation:**
Netloy validates that:

- Directory exists
- Directory is not empty
- Path is absolute or relative to current directory

---

## Examples for .NET

### Linux packages from pre-built binaries

```
# Build for Linux x64
dotnet publish -r linux-x64 -c Release -o ./publish/linux-x64

# Create DEB package
netloy -t deb -r linux-x64 -b ./publish/linux-x64

# Create RPM package (reuse same binaries)
netloy -t rpm -r linux-x64 -b ./publish/linux-x64

# Create AppImage (reuse same binaries)
netloy -t appimage -r linux-x64 -b ./publish/linux-x64
```

### Windows packages with custom build

```
# Build with optimizations
dotnet publish -r win-x64 -c Release \
  -p:PublishTrimmed=true \
  -p:PublishSingleFile=true \
  -o ./publish/win-x64

# Create EXE installer
netloy -t exe -r win-x64 -b ./publish/win-x64

# Create MSI installer (reuse binaries)
netloy -t msi -r win-x64 -b ./publish/win-x64
```

### macOS packages

```
# Build for macOS ARM64
dotnet publish -r osx-arm64 -c Release -o ./publish/osx-arm64

# Create APP bundle
netloy -t app -r osx-arm64 -b ./publish/osx-arm64

# Create DMG (reuse binaries)
netloy -t dmg -r osx-arm64 -b ./publish/osx-arm64
```

---

## Examples for Other Languages

### C/C++ Applications

**Using CMake:**

```
# Build with CMake
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make
cd ..

# Package for Linux
netloy -t deb -r linux-x64 -b ./build/bin

# Package for Windows (cross-compile or on Windows)
netloy -t exe -r win-x64 -b ./build/Release
```

**Using Make:**

```
# Build C application
make clean
make release

# Package as DEB
netloy -t deb -r linux-x64 -b ./bin/release

# Package as RPM
netloy -t rpm -r linux-x64 -b ./bin/release
```

**Using GCC directly:**

```
# Compile your C/C++ app
gcc -o myapp main.c -O3
mkdir -p ./dist
cp myapp ./dist/

# Package it
netloy -t appimage -r linux-x64 -b ./dist
```

---

### Rust Applications

**Standard Rust build:**

```
# Build release binary
cargo build --release

# Copy to staging directory
mkdir -p ./package
cp ./target/release/myapp ./package/

# Package as DEB
netloy -t deb -r linux-x64 -b ./package

# Package as AppImage
netloy -t appimage -r linux-x64 -b ./package
```

**Cross-compilation for Windows:**

```
# Install Windows target
rustup target add x86_64-pc-windows-gnu

# Build for Windows
cargo build --release --target x86_64-pc-windows-gnu

# Prepare binaries
mkdir -p ./package-win
cp ./target/x86_64-pc-windows-gnu/release/myapp.exe ./package-win/

# Package as Windows installer
netloy -t exe -r win-x64 -b ./package-win
```

**Multi-target Rust build:**

```
# Build for multiple platforms
cargo build --release --target x86_64-unknown-linux-gnu
cargo build --release --target aarch64-unknown-linux-gnu

# Package each
mkdir -p ./dist/x64 ./dist/arm64
cp ./target/x86_64-unknown-linux-gnu/release/myapp ./dist/x64/
cp ./target/aarch64-unknown-linux-gnu/release/myapp ./dist/arm64/

netloy -t deb -r linux-x64 -b ./dist/x64 -y
netloy -t deb -r linux-arm64 -b ./dist/arm64 -y
```

---

### Go Applications

**Basic Go build:**

```
# Build Go binary
go build -o myapp

# Prepare for packaging
mkdir -p ./package
cp myapp ./package/

# Package as DEB
netloy -t deb -r linux-x64 -b ./package

# Package as RPM
netloy -t rpm -r linux-x64 -b ./package
```

**Go with optimizations:**

```
# Build optimized binary
CGO_ENABLED=0 go build -ldflags="-s -w" -o myapp

# Package
mkdir -p ./dist
cp myapp ./dist/
netloy -t appimage -r linux-x64 -b ./dist
```

**Cross-compile Go for Windows:**

```
# Build for Windows
GOOS=windows GOARCH=amd64 go build -o myapp.exe

# Package
mkdir -p ./windows
cp myapp.exe ./windows/
netloy -t exe -r win-x64 -b ./windows
```

**Multi-platform Go builds:**

```
# Build for multiple platforms
GOOS=linux GOARCH=amd64 go build -o ./dist/linux-x64/myapp
GOOS=linux GOARCH=arm64 go build -o ./dist/linux-arm64/myapp
GOOS=windows GOARCH=amd64 go build -o ./dist/win-x64/myapp.exe
GOOS=darwin GOARCH=arm64 go build -o ./dist/osx-arm64/myapp

# Package each platform
netloy -t deb -r linux-x64 -b ./dist/linux-x64 -y
netloy -t deb -r linux-arm64 -b ./dist/linux-arm64 -y
netloy -t exe -r win-x64 -b ./dist/win-x64 -y
netloy -t dmg -r osx-arm64 -b ./dist/osx-arm64 -y
```

---

### Python Applications

**Using PyInstaller:**

```
# Install PyInstaller
pip install pyinstaller

# Create standalone executable
pyinstaller --onefile --name myapp app.py

# Package as DEB
netloy -t deb -r linux-x64 -b ./dist

# Package as AppImage
netloy -t appimage -r linux-x64 -b ./dist
```

**Using PyInstaller with dependencies:**

```
# Create executable with all dependencies
pyinstaller --onefile --add-data "config:config" app.py

# Package for Windows
netloy -t exe -r win-x64 -b ./dist
```

**Using Nuitka:**

```
# Compile Python to binary with Nuitka
python -m nuitka --onefile --output-dir=./build app.py

# Package
netloy -t deb -r linux-x64 -b ./build
```

---

### Node.js / Electron Applications

**Using pkg:**

```
# Install pkg
npm install -g pkg

# Build standalone binary
pkg . --targets node18-linux-x64 --output ./dist/myapp

# Package as DEB
netloy -t deb -r linux-x64 -b ./dist
```

**Electron with electron-builder:**

```
# Build Electron app unpacked
npm run build
electron-builder --linux dir

# Package with Netloy
netloy -t appimage -r linux-x64 -b ./dist/linux-unpacked
```

---

### Java Applications

**Using jpackage (JDK 14+):**

```
# Build JAR
mvn clean package

# Create runtime image with jlink
jlink --add-modules java.base,java.desktop \
      --output ./runtime

# Prepare distribution
mkdir -p ./dist
cp target/myapp.jar ./dist/
cp -r ./runtime ./dist/

# Package as DEB
netloy -t deb -r linux-x64 -b ./dist
```

**Using GraalVM Native Image:**

```
# Build native binary
native-image -jar myapp.jar -o myapp

# Package
mkdir -p ./package
cp myapp ./package/
netloy -t rpm -r linux-x64 -b ./package
```

---

### Zig Applications

```
# Build Zig binary
zig build -Doptimize=ReleaseFast

# Prepare for packaging
mkdir -p ./dist
cp ./zig-out/bin/myapp ./dist/

# Package as DEB
netloy -t deb -r linux-x64 -b ./dist
```

---

### Swift Applications

**Linux Swift:**

```
# Build Swift app on Linux
swift build -c release

# Package
mkdir -p ./package
cp .build/release/MyApp ./package/
netloy -t deb -r linux-x64 -b ./package
```

**macOS Swift:**

```
# Build for macOS
swift build -c release

# Package as macOS app
mkdir -p ./package
cp .build/release/MyApp ./package/
netloy -t app -r osx-arm64 -b ./package
```

---

### Nim Applications

```
# Build Nim binary
nim c -d:release --opt:size myapp.nim

# Package
mkdir -p ./dist
cp myapp ./dist/
netloy -t appimage -r linux-x64 -b ./dist
```

---

### Crystal Applications

```
# Build Crystal binary
crystal build --release src/myapp.cr

# Package
mkdir -p ./package
cp myapp ./package/
netloy -t deb -r linux-x64 -b ./package
```

---

## Multi-architecture builds

### .NET multi-arch

```
# Build for multiple architectures
dotnet publish -r linux-x64 -c Release -o ./publish/x64
dotnet publish -r linux-arm64 -c Release -o ./publish/arm64
dotnet publish -r linux-arm -c Release -o ./publish/arm

# Package each architecture
netloy -t deb -r linux-x64 -b ./publish/x64 -y
netloy -t deb -r linux-arm64 -b ./publish/arm64 -y
netloy -t deb -r linux-arm -b ./publish/arm -y
```

### Cross-compilation with Docker

```
# Use Docker for cross-compilation
docker run --rm -v $(pwd):/workspace \
  rust:latest cargo build --release --target aarch64-unknown-linux-gnu

# Package ARM64 binary
mkdir -p ./arm64-dist
cp target/aarch64-unknown-linux-gnu/release/myapp ./arm64-dist/
netloy -t deb -r linux-arm64 -b ./arm64-dist
```

---

## Advanced scenarios

### Using absolute paths

```
netloy -t deb -r linux-x64 -b /home/user/myapp/publish
```

### Using relative paths

```
# Relative to current directory
netloy -t rpm -r linux-x64 -b ../output/linux-x64
```

### With custom output name

```
netloy -t appimage -r linux-x64 -b ./publish -o MyCustomApp
```

### With custom version

```
netloy -t deb -r linux-x64 -b ./publish -v 2.5.0
```

### Packaging with additional files

```
# Build your app
cargo build --release

# Prepare distribution with extra files
mkdir -p ./package
cp ./target/release/myapp ./package/
cp README.md LICENSE ./package/
cp -r ./assets ./package/

# Package everything
netloy -t deb -r linux-x64 -b ./package
```

---

## CI/CD Examples

### GitHub Actions - Multi-language

**.NET:**

```
- name: Build .NET app
  run: dotnet publish -r linux-x64 -c Release -o ./publish

- name: Package as DEB
  run: netloy -t deb -r linux-x64 -b ./publish -y
```

**Rust:**

```
- name: Build Rust app
  run: cargo build --release

- name: Prepare package
  run: |
    mkdir -p ./dist
    cp ./target/release/myapp ./dist/

- name: Package as DEB
  run: netloy -t deb -r linux-x64 -b ./dist -y
```

**Go:**

```
- name: Build Go app
  run: go build -o ./dist/myapp

- name: Package as RPM
  run: netloy -t rpm -r linux-x64 -b ./dist -y
```

**Python:**

```
- name: Build with PyInstaller
  run: pyinstaller --onefile app.py

- name: Package as AppImage
  run: netloy -t appimage -r linux-x64 -b ./dist -y
```

### GitLab CI - Rust example

```
build:
  stage: build
  script:
    - cargo build --release
    - mkdir -p ./package
    - cp ./target/release/myapp ./package/
  artifacts:
    paths:
      - package/

package:deb:
  stage: package
  script:
    - netloy -t deb -r linux-x64 -b ./package -y
  artifacts:
    paths:
      - "*.deb"

package:rpm:
  stage: package
  script:
    - netloy -t rpm -r linux-x64 -b ./package -y
  artifacts:
    paths:
      - "*.rpm"
```

---

## Combining with other options

```
# With custom config path
netloy -t deb -r linux-x64 -b ./publish --config-path ./custom.netloy

# With clean option
netloy -t rpm -r linux-x64 -b ./publish --clean

# With skip-all for automation
netloy -t appimage -r linux-x64 -b ./publish -y

# With custom project path (for config file location)
netloy -t deb -r linux-x64 -b ./publish -p /path/to/project
```

---

## Troubleshooting

### Error: "Binary directory not found"

**Cause:** The path doesn't exist or is incorrect.

**Solution:**

```
# Check if directory exists
ls -la /path/to/binaries

# Use absolute path
netloy -t deb -r linux-x64 -b /absolute/path/to/binaries
```

### Error: "No files found in binary directory"

**Cause:** Directory is empty.

**Solution:**

```
# Verify files exist
ls -la /path/to/binaries

# Build your application first
dotnet publish -r linux-x64 -c Release -o ./binaries
netloy -t deb -r linux-x64 -b ./binaries
```

### Missing runtime dependencies (C/C++, Rust, etc.)

**Problem:** Binary runs on build machine but not on target systems.

**Solution:** Use static linking or include dependencies:

```
# Rust - static linking
cargo build --release --target x86_64-unknown-linux-musl

# C/C++ - static linking
gcc -static -o myapp main.c

# Or include shared libraries in package
mkdir -p ./package/lib
cp /usr/lib/libmylib.so ./package/lib/
netloy -t deb -r linux-x64 -b ./package
```

---

## Performance Benefits

**Build once, package multiple times:**

```
# Single build step (any language)
cargo build --release  # or: go build, make, etc.

# Prepare binaries once
mkdir -p ./package
cp ./target/release/myapp ./package/

# Create multiple package types (fast - no rebuild)
netloy -t deb -r linux-x64 -b ./package -y      # ~5 seconds
netloy -t rpm -r linux-x64 -b ./package -y      # ~5 seconds
netloy -t appimage -r linux-x64 -b ./package -y # ~10 seconds
netloy -t flatpak -r linux-x64 -b ./package -y  # ~15 seconds
```

---

## Best Practices

### Organize binaries by platform

```
dist/
├── linux-x64/
│   └── myapp
├── linux-arm64/
│   └── myapp
├── win-x64/
│   └── myapp.exe
└── osx-arm64/
    └── myapp

# Package each platform
netloy -t deb -r linux-x64 -b ./dist/linux-x64 -y
netloy -t deb -r linux-arm64 -b ./dist/linux-arm64 -y
netloy -t exe -r win-x64 -b ./dist/win-x64 -y
netloy -t dmg -r osx-arm64 -b ./dist/osx-arm64 -y
```

### Include all necessary files

```
# Prepare complete package
mkdir -p ./package
cp ./build/myapp ./package/           # Main binary
cp ./LICENSE ./package/                # License file
cp -r ./assets ./package/              # Assets/resources
cp -r ./lib ./package/                 # Runtime libraries (if needed)

netloy -t deb -r linux-x64 -b ./package
```

### Test binaries before packaging

```
# Build
cargo build --release

# Test
./target/release/myapp --version

# Prepare and package
mkdir -p ./dist
cp ./target/release/myapp ./dist/
netloy -t deb -r linux-x64 -b ./dist
```

---

## See Also

- [Command-Line Reference](Command-Line-Reference.md) - All command-line options
- [Getting Started](Getting-Started.md) - Quick start guide
- [.NET Framework Support](NET-Framework-Support.md) - Using with .NET Framework
- [Package Types](Package-Types.md) - All supported package formats
