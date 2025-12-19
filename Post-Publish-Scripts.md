# Post-Publish Scripts

Post-publish scripts allow you to customize the build process by running custom commands after `dotnet publish` completes and before the final package is created. This is useful for copying additional files, generating resources, or performing custom build steps.

## When Scripts Run

Post-publish scripts execute in this order:

1. **`dotnet publish`** completes (or binary files are copied if using `--binary-path`)
2. **Post-publish script runs** ← You are here
3. **Package creation** starts (EXE, MSI, DEB, RPM, etc.)

At this stage, all compiled application files are available in `${PUBLISH_OUTPUT_DIRECTORY}`, and you can add, modify, or remove files before they're packaged.

---

## Configuration

### Linux/macOS Scripts

```
DotnetPostPublish = ./scripts/post-build.sh
```

This script runs on Linux and macOS builds.

### Windows Scripts

```
DotnetPostPublishOnWindows = scripts\post-build.bat
```

This script runs on Windows builds.

### Platform Detection

Netloy automatically selects the correct script based on the **build machine's OS**, not the target runtime:

- **Building on Windows:** Uses `DotnetPostPublishOnWindows`
- **Building on Linux/macOS:** Uses `DotnetPostPublish`

---

## Script Execution

### Linux/macOS

Scripts are executed with `/bin/bash`:

```
#!/bin/bash
echo "Running post-publish script"
```

- Netloy automatically runs `chmod +x` on your script
- Use shebang (`#!/bin/bash`) for clarity
- Script must return exit code `0` for success

### Windows

Scripts are executed with `cmd.exe`:

```
@echo off
echo Running post-publish script
```

- Use `.bat` or `.cmd` extension
- Script must return exit code `0` for success (`exit /b 0`)

---

## Available Macros

All [macros](Macro-System) are available in two ways:

### Method 1: String Replacement (Before Execution)

Netloy reads your script file and replaces all `${MACRO_NAME}` occurrences with actual values:

**Script:**

```
#!/bin/bash
echo "Building ${APP_FRIENDLY_NAME} version ${APP_VERSION}"
```

**After replacement:**

```
#!/bin/bash
echo "Building My Application version 1.2.3"
```

### Method 2: Environment Variables (During Execution)

All macros are also available as environment variables:

**Linux/macOS:**

```
#!/bin/bash
echo "Building $APP_FRIENDLY_NAME version $APP_VERSION"
echo "Output: $PUBLISH_OUTPUT_DIRECTORY"
```

**Windows:**

```
@echo off
echo Building %APP_FRIENDLY_NAME% version %APP_VERSION%
echo Output: %PUBLISH_OUTPUT_DIRECTORY%
```

### Most Important Macros

#### ${PUBLISH_OUTPUT_DIRECTORY}

Path to the directory containing all published files. Use this to copy or modify build artifacts.

**Example:**

```
cp -r ./assets/* "${PUBLISH_OUTPUT_DIRECTORY}/"
```

#### ${APP_VERSION}

Current application version.

**Example:**

```
echo "${APP_VERSION}" > "${PUBLISH_OUTPUT_DIRECTORY}/version.txt"
```

#### ${APP_BASE_NAME}

Application base name without extension.

**Example:**

```
cp ./config.json "${PUBLISH_OUTPUT_DIRECTORY}/${APP_BASE_NAME}.config.json"
```

#### ${CONF_FILE_DIRECTORY}

Directory containing the `.netloy` configuration file. Useful for referencing files relative to your configuration.

**Example:**

```
cp "${CONF_FILE_DIRECTORY}/assets/"* "${PUBLISH_OUTPUT_DIRECTORY}/"
```

See the complete list in [Macro System](Macro-System).

---

## Common Use Cases

### Copy Additional Files

**Linux/macOS:**

```
#!/bin/bash

# Copy assets
cp -r ./assets/* "${PUBLISH_OUTPUT_DIRECTORY}/"

# Copy configuration files
cp ./config.json "${PUBLISH_OUTPUT_DIRECTORY}/"

# Copy README and LICENSE
cp README.md "${PUBLISH_OUTPUT_DIRECTORY}/"
cp LICENSE "${PUBLISH_OUTPUT_DIRECTORY}/"
```

**Windows:**

```
@echo off

REM Copy assets
xcopy /E /I /Y .\assets\* "%PUBLISH_OUTPUT_DIRECTORY%\"

REM Copy configuration files
copy /Y config.json "%PUBLISH_OUTPUT_DIRECTORY%\"

REM Copy README and LICENSE
copy /Y README.md "%PUBLISH_OUTPUT_DIRECTORY%\"
copy /Y LICENSE "%PUBLISH_OUTPUT_DIRECTORY%\"
```

---

### Generate Version File

**Linux/macOS:**

```
#!/bin/bash

# Create version file
echo "${APP_VERSION}" > "${PUBLISH_OUTPUT_DIRECTORY}/version.txt"

# Create build info file
cat > "${PUBLISH_OUTPUT_DIRECTORY}/build-info.txt" << EOF
Application: ${APP_FRIENDLY_NAME}
Version: ${APP_VERSION}
Build Date: $(date)
Package Type: ${PACKAGE_TYPE}
Architecture: ${PACKAGE_ARCH}
EOF
```

**Windows:**

```
@echo off

REM Create version file
echo %APP_VERSION% > "%PUBLISH_OUTPUT_DIRECTORY%\version.txt"

REM Create build info file
(
echo Application: %APP_FRIENDLY_NAME%
echo Version: %APP_VERSION%
echo Build Date: %DATE% %TIME%
echo Package Type: %PACKAGE_TYPE%
echo Architecture: %PACKAGE_ARCH%
) > "%PUBLISH_OUTPUT_DIRECTORY%\build-info.txt"
```

---

### Download External Dependencies

**Linux/macOS:**

```
#!/bin/bash

# Download runtime dependency
curl -L https://example.com/lib.so -o "${PUBLISH_OUTPUT_DIRECTORY}/lib.so"

# Download and extract archive
cd "${PUBLISH_OUTPUT_DIRECTORY}"
wget https://example.com/assets.tar.gz
tar -xzf assets.tar.gz
rm assets.tar.gz
```

**Windows:**

```
@echo off

REM Download runtime dependency
curl -L https://example.com/lib.dll -o "%PUBLISH_OUTPUT_DIRECTORY%\lib.dll"

REM Use PowerShell to download
powershell -Command "Invoke-WebRequest -Uri 'https://example.com/file.zip' -OutFile '%PUBLISH_OUTPUT_DIRECTORY%\file.zip'"
```

---

### Remove Unnecessary Files

**Linux/macOS:**

```
#!/bin/bash

# Remove debug symbols
rm -f "${PUBLISH_OUTPUT_DIRECTORY}/"*.pdb

# Remove XML documentation
rm -f "${PUBLISH_OUTPUT_DIRECTORY}/"*.xml

# Remove specific unnecessary libraries
rm -f "${PUBLISH_OUTPUT_DIRECTORY}/Unused.dll"
```

**Windows:**

```
@echo off

REM Remove debug symbols
del /F /Q "%PUBLISH_OUTPUT_DIRECTORY%\*.pdb"

REM Remove XML documentation
del /F /Q "%PUBLISH_OUTPUT_DIRECTORY%\*.xml"

REM Remove specific unnecessary libraries
del /F /Q "%PUBLISH_OUTPUT_DIRECTORY%\Unused.dll"
```

---

### Run Code Generation

**Linux/macOS:**

```
#!/bin/bash

# Generate runtime configuration
dotnet run --project ../ConfigGenerator -- --output "${PUBLISH_OUTPUT_DIRECTORY}/generated.json"

# Compile additional resources
cd "${PUBLISH_OUTPUT_DIRECTORY}"
mono resource-compiler.exe --input resources.rc --output resources.bin
```

**Windows:**

```
@echo off

REM Generate runtime configuration
dotnet run --project ..\ConfigGenerator -- --output "%PUBLISH_OUTPUT_DIRECTORY%\generated.json"

REM Compile additional resources
cd /d "%PUBLISH_OUTPUT_DIRECTORY%"
resource-compiler.exe --input resources.rc --output resources.bin
```

---

### Call Multiple Scripts

You can organize complex build steps into multiple scripts:

**Main script (Linux/macOS):**

```
#!/bin/bash
set -e  # Exit on error

echo "Running post-publish tasks..."

# Run individual scripts
"${CONF_FILE_DIRECTORY}/scripts/copy-assets.sh"
"${CONF_FILE_DIRECTORY}/scripts/generate-config.sh"
"${CONF_FILE_DIRECTORY}/scripts/cleanup.sh"

echo "All post-publish tasks completed!"
```

**Main script (Windows):**

```
@echo off
setlocal enabledelayedexpansion

echo Running post-publish tasks...

REM Run individual scripts
call "%CONF_FILE_DIRECTORY%\scripts\copy-assets.bat"
if errorlevel 1 exit /b 1

call "%CONF_FILE_DIRECTORY%\scripts\generate-config.bat"
if errorlevel 1 exit /b 1

call "%CONF_FILE_DIRECTORY%\scripts\cleanup.bat"
if errorlevel 1 exit /b 1

echo All post-publish tasks completed!
exit /b 0
```

---

## Error Handling

### Exit Codes

Scripts **must** return exit code `0` for success. Any non-zero exit code will **stop the build** and throw an error.

**Linux/macOS:**

```
#!/bin/bash

# Stop on any error
set -e

# Your commands here
cp ./file.txt "${PUBLISH_OUTPUT_DIRECTORY}/"

# Explicit success (optional, script exits with 0 by default)
exit 0
```

**Windows:**

```
@echo off

REM Your commands here
copy file.txt "%PUBLISH_OUTPUT_DIRECTORY%\"

REM Check for error
if errorlevel 1 (
    echo Error: Failed to copy file
    exit /b 1
)

REM Explicit success
exit /b 0
```

### Checking Command Success

**Linux/macOS:**

```
#!/bin/bash

if ! cp ./assets/* "${PUBLISH_OUTPUT_DIRECTORY}/"; then
    echo "Error: Failed to copy assets"
    exit 1
fi

# Or use set -e to exit automatically on any error
set -e
cp ./assets/* "${PUBLISH_OUTPUT_DIRECTORY}/"
```

**Windows:**

```
@echo off

xcopy /E /I /Y .\assets\* "%PUBLISH_OUTPUT_DIRECTORY%\"
if errorlevel 1 (
    echo Error: Failed to copy assets
    exit /b 1
)
```

---

## Important Warnings

### Avoid Interactive Commands

**Do not** use commands that wait for user input:

**Bad (Linux/macOS):**

```
read -p "Press enter to continue..."  # ❌ Don't do this
```

**Bad (Windows):**

```
pause  # ❌ Don't do this
```

These commands will cause the build to hang indefinitely.

If your script contains `pause` or `read`, Netloy will display a warning but continue execution.

### Working Directory

Scripts run with their working directory set to the **script's directory**.

To reference files relative to the script:

```
# Good - relative to script location
cp ./assets/* "${PUBLISH_OUTPUT_DIRECTORY}/"

# Also good - absolute path using macro
cp "${CONF_FILE_DIRECTORY}/assets/"* "${PUBLISH_OUTPUT_DIRECTORY}/"
```

---

## Testing Scripts

Test your scripts independently before integrating with Netloy:

**Linux/macOS:**

```
# Set required environment variables
export PUBLISH_OUTPUT_DIRECTORY="/tmp/test-build"
export APP_VERSION="1.0.0"
export APP_BASE_NAME="MyApp"

# Create test directory
mkdir -p "$PUBLISH_OUTPUT_DIRECTORY"

# Run script
./scripts/post-build.sh

# Check exit code
echo "Exit code: $?"
```

**Windows:**

```
REM Set required environment variables
set PUBLISH_OUTPUT_DIRECTORY=C:\temp\test-build
set APP_VERSION=1.0.0
set APP_BASE_NAME=MyApp

REM Create test directory
mkdir "%PUBLISH_OUTPUT_DIRECTORY%"

REM Run script
call scripts\post-build.bat

REM Check exit code
echo Exit code: %ERRORLEVEL%
```

---

## Script Output

All script output (stdout and stderr) is logged by Netloy:

- **stdout:** Logged as info messages
- **stderr (exit code 0):** Logged as warnings
- **stderr (exit code != 0):** Logged as errors

Use `echo` statements to provide feedback:

```
#!/bin/bash
echo "Copying assets..."
cp -r ./assets/* "${PUBLISH_OUTPUT_DIRECTORY}/"
echo "Assets copied successfully!"
```

---

## Cross-Platform Scripts

If you need the same script logic on all platforms, you have two options:

### Option 1: Duplicate Logic

Maintain separate scripts with identical logic:

- `scripts/post-build.sh` (Linux/macOS)
- `scripts/post-build.bat` (Windows)

### Option 2: Use PowerShell Core

PowerShell Core works on all platforms:

```
DotnetPostPublish = scripts/post-build.ps1
DotnetPostPublishOnWindows = scripts/post-build.ps1
```

**PowerShell script:**

```
#!/usr/bin/env pwsh

Write-Host "Building $env:APP_FRIENDLY_NAME version $env:APP_VERSION"

# Copy files
Copy-Item -Recurse ./assets/* "$env:PUBLISH_OUTPUT_DIRECTORY/"

# Create version file
"$env:APP_VERSION" | Out-File -FilePath "$env:PUBLISH_OUTPUT_DIRECTORY/version.txt"

exit 0
```

---

## Complete Example

### Linux/macOS Script

**File:** `scripts/post-build.sh`

```
#!/bin/bash
set -e  # Exit on any error

echo "========================================="
echo "Post-Publish Script for ${APP_FRIENDLY_NAME}"
echo "Version: ${APP_VERSION}"
echo "Output Directory: ${PUBLISH_OUTPUT_DIRECTORY}"
echo "========================================="

# Copy assets
echo "Copying assets..."
cp -r "${CONF_FILE_DIRECTORY}/assets/"* "${PUBLISH_OUTPUT_DIRECTORY}/" 2>/dev/null || true

# Copy documentation
echo "Copying documentation..."
cp "${CONF_FILE_DIRECTORY}/README.md" "${PUBLISH_OUTPUT_DIRECTORY}/"
cp "${CONF_FILE_DIRECTORY}/LICENSE" "${PUBLISH_OUTPUT_DIRECTORY}/"

# Generate version file
echo "Creating version file..."
echo "${APP_VERSION}" > "${PUBLISH_OUTPUT_DIRECTORY}/version.txt"

# Remove debug symbols
echo "Removing debug symbols..."
find "${PUBLISH_OUTPUT_DIRECTORY}" -name "*.pdb" -delete

# Set permissions
echo "Setting executable permissions..."
chmod +x "${PUBLISH_OUTPUT_DIRECTORY}/${APP_BASE_NAME}"

echo "========================================="
echo "Post-publish completed successfully!"
echo "========================================="

exit 0
```

### Windows Script

**File:** `scripts\post-build.bat`

```
@echo off
setlocal enabledelayedexpansion

echo =========================================
echo Post-Publish Script for %APP_FRIENDLY_NAME%
echo Version: %APP_VERSION%
echo Output Directory: %PUBLISH_OUTPUT_DIRECTORY%
echo =========================================

REM Copy assets
echo Copying assets...
xcopy /E /I /Y /Q "%CONF_FILE_DIRECTORY%\assets\*" "%PUBLISH_OUTPUT_DIRECTORY%\" 2>nul

REM Copy documentation
echo Copying documentation...
copy /Y "%CONF_FILE_DIRECTORY%\README.md" "%PUBLISH_OUTPUT_DIRECTORY%\" >nul
copy /Y "%CONF_FILE_DIRECTORY%\LICENSE" "%PUBLISH_OUTPUT_DIRECTORY%\" >nul

REM Generate version file
echo Creating version file...
echo %APP_VERSION% > "%PUBLISH_OUTPUT_DIRECTORY%\version.txt"

REM Remove debug symbols
echo Removing debug symbols...
del /F /Q "%PUBLISH_OUTPUT_DIRECTORY%\*.pdb" 2>nul

echo =========================================
echo Post-publish completed successfully!
echo =========================================

exit /b 0
```

---

## See Also

- [Macro System](Macro-System) - All available macros for scripts
- [Configuration Reference](Configuration-Reference) - `DotnetPostPublish` and `DotnetPostPublishOnWindows`
- [Getting Started](Getting-Started) - Build workflow overview
