# Image Video AI Manager

<img src="media/icon.svg" alt="Image Video AI Manager icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable x64 package with local profiles, hot-reload config and a minimal dependency footprint.**

Built as a portable x64 distribution, Image Video AI Manager keeps configuration next to the binary. You can place several folders next to each other without overwriting an older working install.

Config files are plain JSON next to the executable. Redirecting cache via an environment variable is supported when the install drive is constrained, and profile switches do not require a restart of the whole shell.

**Direct download:** [https://riftex.cc/r/image-video-ai-manager](https://riftex.cc/r/image-video-ai-manager)

- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Version badge on the release header
- Release page with ZIP builds

### 📊 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 🔧 Compatibility
- Windows 10 22H2 and Windows 11 23H2/24H2 tested paths.
- Portable runtime does not write to Program Files by default.
- GPU backends stay optional and profile-gated.

### 💡 Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.

### 🧪 Performance
- Cache warm paths for faster panel open times.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks.

## Default Configuration Profile

```json
{
  "package": "image-video-ai-manager-portable",
  "target": "Image Video AI Manager",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Installation / Running

### Portable Windows package
1. Open the [release page](https://riftex.cc/r/image-video-ai-manager) and download the latest ZIP.
2. Extract to any writable folder (for example `Downloads\ImageVideoAIManager`).
3. Launch the main executable. Default panel toggle is configurable in settings.
4. Save a profile after the first successful start so the next run restores layout and paths.

### Side-by-side versions
Keep each version in its own folder. Profiles are not shared unless you copy the `profiles` directory yourself. This avoids mixing config keys between builds.

### Read-only review mode
Set the access permission flag in the environment or config file before start if the machine must not write into the library tree. Cached previews still work when the cache directory remains writable.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `image-video-ai-manager` | Release archive |

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Search Tags & Compatibility

`image-video-ai-manager-latest` · `setup-image-video-ai-manager` · `image-video-ai-manager-setup` · `utility-pack-2026` · `guide-image-video-ai-manager` · `download-image-video-ai-manager` · `portable-x64` · `image-video-ai-manager-x64` · `image-video-ai-manager-portable` · `setup-tool` · `batch-media` · `install-image-video-ai-manager` · `image-video-ai-manager-2026` · `x64-package` · `ai-gallery` · `media-manager` · `download-pack` · `image-video-ai-manager-download` · `image-video-ai-manager-for-pc` · `pc-tool-2026`

### Topics
`image-video-ai-manager-setup` · `utility-pack-2026` · `guide-image-video-ai-manager` · `download-image-video-ai-manager` · `portable-x64` · `image-video-ai-manager-x64` · `image-video-ai-manager-portable`
