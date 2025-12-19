# CI/CD Integration

Netloy integrates seamlessly with CI/CD platforms to automate package building and deployment. This guide shows how to set up automated builds for GitHub Actions, GitLab CI, Azure Pipelines, and other platforms.

---

## GitHub Actions

GitHub Actions provides an excellent platform for building cross-platform packages automatically when you push tags or commits.

### Complete Workflow Example

Here's a production-ready workflow that builds packages for Windows, Linux, and macOS:

```
name: Build and Release with Netloy

on:
  push:
    tags:
      - "v*"

jobs:
  build-windows:
    runs-on: windows-latest
    strategy:
      matrix:
        rid: ["win-x64", "win-arm64"]
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v5

      - name: Setup .NET
        uses: actions/setup-dotnet@v5
        with:
          dotnet-version: 9.x.x

      - name: Install Inno Setup
        run: choco install innosetup -y

      - name: Install Netloy
        run: dotnet tool install -g Netloy

      - name: Restore Dependencies
        run: dotnet restore

      - name: Build Windows EXE Installer
        run: netloy -t exe -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Build Windows MSI Installer
        run: netloy -t msi -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Build Windows Portable ZIP
        run: netloy -t portable -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Upload Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: Windows-${{ matrix.rid }}-Packages
          path: ./output/*

  build-linux:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        rid: ["linux-x64", "linux-arm64"]
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v5

      - name: Setup .NET
        uses: actions/setup-dotnet@v5
        with:
          dotnet-version: 9.x.x

      - name: Install System Dependencies
        run: |
          sudo apt update
          sudo apt-get install -y rpm zstd fuse libfuse2

      - name: Install AppImageTool (x64)
        if: matrix.rid == 'linux-x64'
        run: |
          wget https://github.com/AppImage/appimagetool/releases/download/continuous/appimagetool-x86_64.AppImage
          chmod +x ./appimagetool-x86_64.AppImage
          sudo mv ./appimagetool-x86_64.AppImage /usr/local/bin/appimagetool
          echo "/usr/local/bin" >> $GITHUB_PATH

      - name: Install AppImageTool (ARM64)
        if: matrix.rid == 'linux-arm64'
        run: |
          wget https://github.com/AppImage/appimagetool/releases/download/continuous/appimagetool-aarch64.AppImage
          chmod +x ./appimagetool-aarch64.AppImage
          sudo mv ./appimagetool-aarch64.AppImage /usr/local/bin/appimagetool
          echo "/usr/local/bin" >> $GITHUB_PATH

      - name: Install Netloy
        run: dotnet tool install -g Netloy

      - name: Restore Dependencies
        run: dotnet restore

      - name: Build DEB Package
        run: netloy -t deb -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Build RPM Package
        run: netloy -t rpm -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Build AppImage
        run: netloy -t appimage -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Build Flatpak
        if: matrix.rid == 'linux-x64'
        run: |
          sudo apt-get install -y flatpak flatpak-builder
          netloy -t flatpak -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Upload Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: Linux-${{ matrix.rid }}-Packages
          path: ./output/*

  build-macos:
    runs-on: macos-latest
    strategy:
      matrix:
        rid: ["osx-x64", "osx-arm64"]
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v5

      - name: Setup .NET
        uses: actions/setup-dotnet@v5
        with:
          dotnet-version: 9.x.x

      - name: Install Netloy
        run: dotnet tool install -g Netloy

      - name: Restore Dependencies
        run: dotnet restore

      - name: Build macOS App Bundle
        run: netloy -t app -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Build macOS DMG
        run: netloy -t dmg -r ${{ matrix.rid }} --skip-all --config-path Deploy/MyApp.netloy

      - name: Upload Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: macOS-${{ matrix.rid }}-Packages
          path: ./output/*

  release:
    needs: [build-windows, build-linux, build-macos]
    runs-on: ubuntu-latest
    steps:
      - name: Download All Artifacts
        uses: actions/download-artifact@v4
        with:
          path: artifacts/

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          name: Release ${{ github.ref_name }}
          files: artifacts/**/*
          token: ${{ secrets.GITHUB_TOKEN }}
```

### Workflow Breakdown

#### Platform-Specific Build Jobs

Each platform (Windows, Linux, macOS) has its own job with a matrix strategy for multiple architectures:

- **Windows**: Builds EXE, MSI, and Portable packages for `win-x64` and `win-arm64`
- **Linux**: Builds DEB, RPM, AppImage, and Flatpak packages for `linux-x64` and `linux-arm64`
- **macOS**: Builds App Bundle and DMG for `osx-x64` and `osx-arm64`

#### Release Job

Collects all artifacts from previous jobs and creates a GitHub Release with all packages attached.

---

## Key CI/CD Options

### Skip Confirmation Prompts

Use `--skip-all` to automatically accept all prompts in CI environments:

```
netloy -t deb -r linux-x64 --skip-all --config-path Deploy/MyApp.netloy
```

### Verbose Output

Enable detailed logging for debugging CI builds:

```
netloy -t msi -r win-x64 --verbose --config-path Deploy/MyApp.netloy
```

### Override Version

Override the version from configuration file:

```
netloy -t rpm -r linux-x64 --app-version ${{ version }} --config-path Deploy/MyApp.netloy
```

### Custom Output Directory

Specify a custom output directory for artifacts:

```
netloy -t appimage -r linux-x64 -o ./artifacts --config-path Deploy/MyApp.netloy
```

---

## GitLab CI/CD

Example `.gitlab-ci.yml` configuration:

```
stages:
  - build
  - release

variables:
  DOTNET_VERSION: "9.0"

build-windows:
  stage: build
  tags:
    - windows
  script:
    - choco install innosetup -y
    - dotnet tool install -g Netloy
    - dotnet restore
    - netloy -t exe -r win-x64 --skip-all --config-path Deploy/MyApp.netloy
    - netloy -t msi -r win-x64 --skip-all --config-path Deploy/MyApp.netloy
  artifacts:
    paths:
      - output/*
    expire_in: 1 week

build-linux:
  stage: build
  image: mcr.microsoft.com/dotnet/sdk:9.0
  script:
    - apt update && apt install -y rpm zstd
    - dotnet tool install -g Netloy
    - export PATH="$PATH:$HOME/.dotnet/tools"
    - dotnet restore
    - netloy -t deb -r linux-x64 --skip-all --config-path Deploy/MyApp.netloy
    - netloy -t rpm -r linux-x64 --skip-all --config-path Deploy/MyApp.netloy
  artifacts:
    paths:
      - output/*
    expire_in: 1 week

build-macos:
  stage: build
  tags:
    - macos
  script:
    - dotnet tool install -g Netloy
    - export PATH="$PATH:$HOME/.dotnet/tools"
    - dotnet restore
    - netloy -t app -r osx-arm64 --skip-all --config-path Deploy/MyApp.netloy
    - netloy -t dmg -r osx-arm64 --skip-all --config-path Deploy/MyApp.netloy
  artifacts:
    paths:
      - output/*
    expire_in: 1 week

release:
  stage: release
  image: registry.gitlab.com/gitlab-org/release-cli:latest
  script:
    - echo "Creating release..."
  release:
    tag_name: $CI_COMMIT_TAG
    description: "Release $CI_COMMIT_TAG"
    assets:
      links:
        - name: "All Packages"
          url: "$CI_PROJECT_URL/-/jobs/artifacts/$CI_COMMIT_TAG/browse/output?job=build-windows"
  only:
    - tags
```

---

## Azure Pipelines

Example `azure-pipelines.yml`:

```
trigger:
  tags:
    include:
      - v*

pool:
  vmImage: 'ubuntu-latest'

stages:
  - stage: Build
    jobs:
      - job: BuildWindows
        pool:
          vmImage: 'windows-latest'
        strategy:
          matrix:
            x64:
              rid: 'win-x64'
            arm64:
              rid: 'win-arm64'
        steps:
          - task: UseDotNet@2
            inputs:
              version: '9.x'

          - script: choco install innosetup -y
            displayName: 'Install Inno Setup'

          - script: dotnet tool install -g Netloy
            displayName: 'Install Netloy'

          - script: dotnet restore
            displayName: 'Restore Dependencies'

          - script: netloy -t exe -r $(rid) --skip-all --config-path Deploy/MyApp.netloy
            displayName: 'Build EXE'

          - script: netloy -t msi -r $(rid) --skip-all --config-path Deploy/MyApp.netloy
            displayName: 'Build MSI'

          - task: PublishBuildArtifacts@1
            inputs:
              pathToPublish: 'output'
              artifactName: 'windows-$(rid)'

      - job: BuildLinux
        pool:
          vmImage: 'ubuntu-latest'
        strategy:
          matrix:
            x64:
              rid: 'linux-x64'
            arm64:
              rid: 'linux-arm64'
        steps:
          - task: UseDotNet@2
            inputs:
              version: '9.x'

          - script: |
              sudo apt update
              sudo apt-get install -y rpm zstd
            displayName: 'Install Dependencies'

          - script: dotnet tool install -g Netloy
            displayName: 'Install Netloy'

          - script: dotnet restore
            displayName: 'Restore Dependencies'

          - script: netloy -t deb -r $(rid) --skip-all --config-path Deploy/MyApp.netloy
            displayName: 'Build DEB'

          - script: netloy -t rpm -r $(rid) --skip-all --config-path Deploy/MyApp.netloy
            displayName: 'Build RPM'

          - task: PublishBuildArtifacts@1
            inputs:
              pathToPublish: 'output'
              artifactName: 'linux-$(rid)'
```

---

## Docker-Based CI

For containerized builds, use official .NET SDK images:

```
FROM mcr.microsoft.com/dotnet/sdk:9.0

# Install system dependencies
RUN apt update && apt install -y \
    rpm \
    zstd \
    fuse \
    libfuse2

# Install Netloy
RUN dotnet tool install -g Netloy
ENV PATH="${PATH}:/root/.dotnet/tools"

# Build packages
WORKDIR /workspace
COPY . .
RUN dotnet restore
RUN netloy -t deb -r linux-x64 --skip-all --config-path Deploy/MyApp.netloy
```

---

## Platform-Specific Dependencies

### Windows Runners

Required tools:

- Inno Setup (for EXE packages): `choco install innosetup -y`
- WiX Toolset (for MSI packages): Automatically downloaded by Netloy

### Linux Runners

Required packages:

```
sudo apt update
sudo apt-get install -y rpm zstd fuse libfuse2
```

For Flatpak builds:

```
sudo apt-get install -y flatpak flatpak-builder
```

For AppImage builds, download AppImageTool:

```
# x86_64
wget https://github.com/AppImage/appimagetool/releases/download/continuous/appimagetool-x86_64.AppImage
chmod +x appimagetool-x86_64.AppImage
sudo mv appimagetool-x86_64.AppImage /usr/local/bin/appimagetool

# ARM64
wget https://github.com/AppImage/appimagetool/releases/download/continuous/appimagetool-aarch64.AppImage
chmod +x appimagetool-aarch64.AppImage
sudo mv appimagetool-aarch64.AppImage /usr/local/bin/appimagetool
```

### macOS Runners

Required tools:

- Xcode Command Line Tools (pre-installed on GitHub Actions macOS runners)

---

## Best Practices

### Version Management

Extract version from Git tags and pass to Netloy:

```
version="${GITHUB_REF_NAME#v}"
netloy -t msi -r win-x64 --app-version $version --config-path Deploy/MyApp.netloy
```

Or use the `AppVersionRelease` in your configuration file with macro substitution.

### Artifact Management

Organize artifacts by platform and architecture:

```
- name: Upload Artifacts
  uses: actions/upload-artifact@v4
  with:
    name: Windows-${{ matrix.rid }}-Packages
    path: ./output/*
```

### Clean Builds

Use `--clean` to remove temporary build files and save artifact storage:

```
netloy -t appimage -r linux-x64 --clean --config-path Deploy/MyApp.netloy
```

### Caching

Cache .NET dependencies to speed up builds:

```
- name: Cache .NET packages
  uses: actions/cache@v4
  with:
    path: ~/.nuget/packages
    key: ${{ runner.os }}-nuget-${{ hashFiles('**/*.csproj') }}
    restore-keys: |
      ${{ runner.os }}-nuget-
```

---

## Troubleshooting CI Builds

### Permission Denied Errors

Ensure scripts have execute permissions:

```
chmod +x ./Deploy/scripts/*.sh
```

### Missing Dependencies

Always install platform-specific dependencies before building:

```
- name: Install Dependencies
  run: sudo apt-get install -y rpm zstd
```

### Tool Not Found

Ensure Netloy is in PATH after installation:

```
dotnet tool install -g Netloy
export PATH="$PATH:$HOME/.dotnet/tools"
```

### Timeout Issues

Increase timeout for large projects:

```
- name: Build Package
  timeout-minutes: 30
  run: netloy -t flatpak -r linux-x64 --config-path Deploy/MyApp.netloy
```

---

## Security Considerations

### Secrets Management

Never commit sensitive data. Use CI platform secrets:

```
env:
  APPLE_CERTIFICATE: ${{ secrets.APPLE_CERTIFICATE }}
  APPLE_PASSWORD: ${{ secrets.APPLE_PASSWORD }}
```

---

## Example Projects

For complete working examples, see:

- [Cross-platform Download Manager (CDM)](https://github.com/adel-bakhshi/CrossPlatformDownloadManager/tree/master/.github/workflows)
- [Music Player in .Net Framework](https://github.com/adel-bakhshi/MusicPlayerProject/tree/master/.github/workflows)

---

## Next Steps

- [Command Line Reference](Command-Line-Reference) - All available CLI options
- [Configuration Reference](Configuration-Reference) - Complete configuration guide
- [Platform-Specific Guides](Platform-Specific-Guides) - Platform-specific packaging details
- [Post-Publish Scripts](Post-Publish-Scripts) - Automate custom build steps
