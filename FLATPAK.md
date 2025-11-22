# Flatpak Packaging for Wealthfolio

This guide explains how to build and distribute Wealthfolio as a Flatpak package.

## What is Flatpak?

Flatpak is a universal packaging system for Linux that:
- Works across all major Linux distributions (Ubuntu, Fedora, Arch, etc.)
- Sandboxes applications for better security
- Bundles all dependencies (no dependency conflicts)
- Makes app distribution easier through Flathub

## Files Overview

### 1. `com.teymz.wealthfolio.json`
The Flatpak manifest file that describes how to build the application. It includes:
- **Runtime**: `org.freedesktop.Platform` (version 24.08) - The base system libraries
- **SDK**: Includes Rust and Node.js extensions for building
- **Permissions** (finish-args):
  - Graphics: Wayland and X11 support with hardware acceleration
  - Network: Required for fetching market data
  - Filesystem: Access to user data directories for storing portfolio data
- **Build steps**: Installs pnpm, builds the Tauri app, and packages it

### 2. `com.teymz.wealthfolio.desktop`
Desktop entry file that integrates the app with Linux desktop environments:
- Adds Wealthfolio to application menus
- Defines the app name, icon, and category
- Specifies how to launch the application

### 3. `com.teymz.wealthfolio.metainfo.xml`
AppStream metadata for app stores (like Flathub):
- App description and screenshots
- Release history
- Developer information
- Categories and keywords for discoverability

## Prerequisites

To build the Flatpak, you need:

```bash
# Install Flatpak
sudo apt install flatpak  # Ubuntu/Debian
sudo dnf install flatpak  # Fedora
sudo pacman -S flatpak    # Arch Linux

# Add Flathub repository
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Install Flatpak Builder
flatpak install flathub org.flatpak.Builder

# Install the runtime and SDK
flatpak install flathub org.freedesktop.Platform//24.08
flatpak install flathub org.freedesktop.Sdk//24.08

# Install SDK extensions for Rust and Node.js
flatpak install flathub org.freedesktop.Sdk.Extension.rust-stable//24.08
flatpak install flathub org.freedesktop.Sdk.Extension.node20//24.08
```

## Building the Flatpak

### Option 1: Build Locally (Development)

Build and install locally for testing:

```bash
# Build the Flatpak (this will take some time on first run)
flatpak-builder --user --install --force-clean build-dir com.teymz.wealthfolio.json

# Run the application
flatpak run com.teymz.wealthfolio
```

### Option 2: Build a Bundle for Distribution

Create a single-file bundle that can be distributed:

```bash
# Build the application
flatpak-builder --repo=repo --force-clean build-dir com.teymz.wealthfolio.json

# Create a bundle file
flatpak build-bundle repo wealthfolio.flatpak com.teymz.wealthfolio

# Users can install it with:
# flatpak install wealthfolio.flatpak
```

### Option 3: Build for Flathub (Public Distribution)

To publish on Flathub:

1. Fork the [Flathub repository](https://github.com/flathub/flathub)
2. Create a new repository: `com.teymz.wealthfolio`
3. Add the manifest files (`com.teymz.wealthfolio.json`, `.desktop`, `.metainfo.xml`)
4. Submit a pull request to Flathub following their [submission guidelines](https://docs.flathub.org/docs/for-app-authors/submission)

## Testing the Flatpak

After installation, test the application:

```bash
# Run the application
flatpak run com.teymz.wealthfolio

# Check application info
flatpak info com.teymz.wealthfolio

# View logs
flatpak run --command=sh com.teymz.wealthfolio
# Then inside the sandbox, run the app to see console output
```

## Debugging

If you encounter issues during the build:

```bash
# Build with verbose output
flatpak-builder --user --install --force-clean -v build-dir com.teymz.wealthfolio.json

# Enter the build environment for debugging
flatpak-builder --run build-dir com.teymz.wealthfolio.json sh

# Check specific module build
flatpak-builder --force-clean --stop-at=wealthfolio build-dir com.teymz.wealthfolio.json
```

## Permissions Explained

The app requests these permissions in the manifest:

- `--share=ipc`: Inter-process communication (required for GUI)
- `--socket=fallback-x11`: X11 display server access (for older systems)
- `--socket=wayland`: Wayland display server access (modern Linux)
- `--device=dri`: Direct Rendering Infrastructure (hardware graphics acceleration)
- `--share=network`: Network access (for fetching market data and updates)
- `--filesystem=xdg-data/wealthfolio:create`: Access to `~/.local/share/wealthfolio` for app data
- `--filesystem=xdg-config/wealthfolio:create`: Access to `~/.config/wealthfolio` for configuration

These permissions follow the principle of least privilege - the app only gets access to what it needs.

## Data Storage

When running as a Flatpak:
- Database: `~/.var/app/com.teymz.wealthfolio/data/wealthfolio/`
- Config: `~/.var/app/com.teymz.wealthfolio/config/wealthfolio/`

Note: Flatpak apps run in a sandbox and have their own isolated directories.

## Updating the Flatpak

To update the Flatpak for new versions:

1. Update the `tag` in `com.teymz.wealthfolio.json` sources section
2. Update the version in `com.teymz.wealthfolio.metainfo.xml` releases section
3. Rebuild and redistribute

## Troubleshooting

### Build fails during pnpm install
- Ensure network access is enabled in build-options
- Check that the Cargo cache directory has proper permissions

### Application won't start
- Verify all required runtimes are installed
- Check permissions in the manifest
- Review logs with `journalctl --user -xe`

### Database or data issues
- Ensure filesystem permissions are correctly set
- Check if the app can create directories in the designated paths

## Resources

- [Flatpak Documentation](https://docs.flatpak.org/)
- [Flathub Submission Guide](https://docs.flathub.org/)
- [Flatpak Builder Reference](https://docs.flatpak.org/en/latest/flatpak-builder.html)
- [AppStream Metadata Guidelines](https://www.freedesktop.org/software/appstream/docs/)

## Notes

- The build process downloads and compiles all dependencies, so first build will take significant time
- Subsequent builds use cached data and are much faster
- The Flatpak includes both the Rust backend and the web frontend built with Tauri
- All dependencies (Rust crates, npm packages) are bundled in the final package
