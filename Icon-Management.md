# Icon Management

Netloy requires platform-specific icon files for different package types. This guide explains how to prepare and manage icons for your application.

## Required Icon Formats by Platform

### Windows (EXE, MSI)

- **Format:** `.ico` (Windows Icon)
- **Required:** Yes
- **Recommended sizes:** Multiple sizes embedded in one `.ico` file (16×16, 32×32, 48×48, 256×256)

### macOS (APP, DMG)

- **Format:** `.icns` (Apple Icon Image)
- **Required:** Yes
- **Recommended sizes:** Multiple sizes embedded in one `.icns` file

### Linux (DEB, RPM, AppImage, Flatpak, Pacman)

- **Format:** `.svg` (Scalable Vector Graphics) **preferred**, or `.png` files
- **Required:** Yes
- **PNG sizes:** 16×16, 32×32, 48×48, 64×64, 128×128, 256×256, 512×512

---

## Icon Configuration

Add icon files to your configuration:

```
IconFiles = """
Deploy/icons/app-icon.svg
Deploy/icons/app-icon.ico
Deploy/icons/app-icon.icns
"""
```

---

## Automatic Icon Generation

Netloy can automatically generate multiple PNG sizes from a single source image.

### Prerequisites

You must provide **one** of the following:

- A `.1024x1024.png` file (1024×1024 pixels PNG image)

### Configuration

```
AutoGenerateIcons = true

IconFiles = """
Deploy/icons/app-icon.1024x1024.png
Deploy/icons/app-icon.ico
Deploy/icons/app-icon.icns
"""
```

### What Gets Generated

When `AutoGenerateIcons = true`, Netloy automatically creates PNG files in these sizes:

- 16×16
- 24×24
- 32×32
- 48×48
- 64×64
- 96×96
- 128×128
- 256×256
- 512×512
- 1024×1024

All generated PNG files follow the naming convention: `AppBaseName.SIZExSIZE.png`

**Example:** If `AppBaseName = MyApp`, generated files will be:

```
MyApp.16x16.png
MyApp.32x32.png
MyApp.64x64.png
...
MyApp.1024x1024.png
```

### Important Notes

- **ICO and ICNS files are NOT generated automatically.** You must provide these files yourself for Windows and macOS packages.
- Only PNG-to-PNG conversion is supported.
- The source `.1024x1024.png` file must be exactly 1024×1024 pixels.
- Generated icons are placed in a temporary directory and referenced automatically.

---

## Manual Icon Management

If you prefer full control over your icons, set `AutoGenerateIcons = false` (default) and provide all icon files manually.

### PNG File Naming Convention

PNG icon files **must** follow this naming format:

```
name.SIZExSIZE.png
```

**Valid examples:**

```
app-icon.16x16.png
app-icon.32x32.png
app-icon.64x64.png
app-icon.256x256.png
```

**Invalid examples:**

```
app-icon.16.png          ❌ Wrong format
app-icon-16x16.png       ❌ Wrong separator
app-icon_32x32.png       ❌ Wrong separator
```

### Standard Icon Sizes

Netloy recognizes these standard sizes:

- 16×16
- 24×24
- 32×32
- 48×48
- 64×64
- 96×96
- 128×128
- 256×256
- 512×512
- 1024×1024

PNG files with non-standard sizes will be ignored.

---

## Icon Selection for Packages

Netloy automatically selects the appropriate icon for each package type:

### Windows Packages (EXE, MSI)

- Uses the `.ico` file from `IconFiles`
- If multiple `.ico` files exist, the first one is used

### macOS Packages (APP, DMG)

- Uses the `.icns` file from `IconFiles`
- If multiple `.icns` files exist, the first one is used

### Linux Packages (DEB, RPM, AppImage, Flatpak, Pacman)

1. **Prefers SVG:** If a `.svg` file exists, it's used as the primary icon
2. **Falls back to PNG:** If no SVG, uses the largest available PNG file
3. **Multiple PNGs:** All PNG sizes are included in the package for different display contexts

---

## Creating Platform-Specific Icons

### Creating .ico Files (Windows)

You can create `.ico` files using various tools:

**Online tools:**

- [ICO Convert](https://icoconvert.com/)
- [ConvertICO](https://convertio.co/png-ico/)

**Desktop tools:**

- GIMP (File → Export As → .ico)
- ImageMagick:
  ```
  magick convert icon.png -define icon:auto-resize=256,128,64,48,32,16 icon.ico
  ```

**Recommended sizes to embed:** 16×16, 32×32, 48×48, 256×256

---

### Creating .icns Files (macOS)

**Using iconutil (macOS only):**

1. Create an `icon.iconset` directory with these files:

   ```
   icon_16x16.png
   icon_16x16@2x.png (32×32)
   icon_32x32.png
   icon_32x32@2x.png (64×64)
   icon_128x128.png
   icon_128x128@2x.png (256×256)
   icon_256x256.png
   icon_256x256@2x.png (512×512)
   icon_512x512.png
   icon_512x512@2x.png (1024×1024)
   ```

2. Run:
   ```
   iconutil -c icns icon.iconset
   ```

**Using ImageMagick with libicns:**

```
png2icns icon.icns icon_16x16.png icon_32x32.png icon_128x128.png icon_256x256.png icon_512x512.png
```

**Online tools:**

- [CloudConvert](https://cloudconvert.com/png-to-icns)
- [AnyConv](https://anyconv.com/png-to-icns-converter/)

---

### Creating .svg Files (Linux)

For best results on Linux, provide a **scalable SVG** icon:

- Use vector graphics software like Inkscape or Adobe Illustrator
- Keep the design simple and recognizable at small sizes
- Use a square canvas (e.g., 512×512 or 1024×1024 viewBox)
- Avoid fine details that won't be visible when scaled down

**Converting PNG to SVG** (not recommended, but possible):

```
# Using potrace (creates traced vector from bitmap)
potrace -s -o icon.svg icon.png
```

**Note:** Converting raster (PNG) to vector (SVG) typically produces poor results. It's better to design in vector format from the start.

---

## Complete Icon Setup Example

### Option 1: Automatic Generation (Recommended for Cross-Platform)

```
AutoGenerateIcons = true

IconFiles = """
Deploy/icons/myapp.1024x1024.png
Deploy/icons/myapp.ico
Deploy/icons/myapp.icns
"""
```

**What you need to prepare:**

- One high-quality 1024×1024 PNG
- One `.ico` file for Windows
- One `.icns` file for macOS

Netloy generates all PNG sizes automatically.

---

### Option 2: Manual Control (All Platforms)

```
AutoGenerateIcons = false

IconFiles = """
Deploy/icons/myapp.svg
Deploy/icons/myapp.16x16.png
Deploy/icons/myapp.32x32.png
Deploy/icons/myapp.48x48.png
Deploy/icons/myapp.64x64.png
Deploy/icons/myapp.128x128.png
Deploy/icons/myapp.256x256.png
Deploy/icons/myapp.512x512.png
Deploy/icons/myapp.ico
Deploy/icons/myapp.icns
"""
```

**What you need to prepare:**

- One SVG file for Linux
- All PNG sizes for Linux
- One `.ico` file for Windows
- One `.icns` file for macOS

---

### Option 3: Platform-Specific (Linux Only)

```
AutoGenerateIcons = true

IconFiles = Deploy/icons/myapp.1024x1024.png
```

**What you need to prepare:**

- One 1024×1024 PNG

This is sufficient for Linux packages only. Windows and macOS packages will fail without `.ico` and `.icns` files.

---

## Icon Location in Packages

Icons are installed to platform-specific locations:

### Linux

- **DEB/RPM:** `/usr/share/icons/hicolor/{size}/apps/{AppId}.png`
- **Flatpak:** `/app/share/icons/hicolor/{size}/apps/{AppId}.png`
- **AppImage:** Icons embedded in the AppImage file

### Windows

- **EXE:** Icon embedded in the executable
- **MSI:** Icon shown in Add/Remove Programs

### macOS

- **APP/DMG:** Icon embedded in the `.app` bundle at `Contents/Resources/{AppBaseName}.icns`

---

## Troubleshooting

### Error: "No .svg or .1024x1024.png icon found"

**Solution:** When `AutoGenerateIcons = true`, you must provide a `.1024x1024.png` file:

```
IconFiles = Deploy/icons/myapp.1024x1024.png
```

---

### PNG icons are not being used

**Check:**

1. File names follow the `name.SIZExSIZE.png` format exactly
2. Sizes are standard (16, 32, 64, 128, 256, 512, 1024)
3. Files exist at the specified paths

---

### Icons look blurry on Windows

**Solution:** Create a proper `.ico` file with multiple embedded sizes instead of converting a single PNG.

---

### Icons don't appear in Linux software centers

**Check:**

1. SVG or PNG icons are provided
2. `AppId` matches the icon filename
3. Desktop file and metainfo file reference icons correctly

---

## Best Practices

1. **Always provide platform-specific formats:** Don't rely on automatic conversion that doesn't exist
2. **Use SVG for Linux when possible:** Scalable icons look better at all sizes
3. **Test icons at small sizes:** Ensure your icon is recognizable at 16×16 pixels
4. **Use consistent design:** Keep the same visual identity across all icon sizes
5. **Embed multiple sizes in ICO files:** Windows displays different sizes in different contexts
6. **Use high-quality source images:** Start with at least 1024×1024 pixels

---

## See Also

- [Configuration Reference](Configuration-Reference) - `IconFiles` and `AutoGenerateIcons` options
- [Desktop Integration](Desktop-Integration) - How icons are referenced in desktop files
- [Platform-Specific Guides](Platform-Specific-Guides) - Icon requirements for each platform
