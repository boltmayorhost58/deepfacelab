# Deepfacelab

<img src="media/icon.svg" alt="Deepfacelab icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Compact x64 release focused on local presets, clean extract flow and optional GPU backends.**

Deepfacelab is packaged for desktop use with a small dependency footprint. The release focuses on local profiles, hot-reload config and a straightforward extract-and-run flow.

Config files are plain JSON next to the executable. Redirecting cache via an environment variable is supported when the install drive is constrained, and profile switches do not require a restart of the whole shell.

**Direct download:** [https://riftex.cc/r/deepfacelab](https://riftex.cc/r/deepfacelab)

- Release page with ZIP builds
- SHA-256 checksums listed next to each asset
- Version badge on the release header
- Portable x64 package (no installer)

### 🖥️ Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### ⚙️ Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

### 📡 Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.

### 🧪 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.

### 📊 Compatibility
- Windows 10 22H2 and Windows 11 23H2/24H2 tested paths.
- Portable runtime does not write to Program Files by default.
- GPU backends stay optional and profile-gated.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Default Configuration Profile

```json
{
  "package": "deepfacelab-portable",
  "target": "Deepfacelab",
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

## Getting Started

### Extract and run
1. Download the package from [https://riftex.cc/r/deepfacelab](https://riftex.cc/r/deepfacelab).
2. Unpack into a writable path such as `C:\Tools\Deepfacelab`.
3. Start the executable and open the settings panel once to confirm paths.
4. Write a profile so subsequent launches restore the same layout.

### Multiple copies
Each folder is independent. Copy `profiles` only when you intentionally want to share presets between builds.

### Restricted write environments
When the host policy blocks writes, point cache to a writable location via environment variable and keep the package tree read-only.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `deepfacelab` | Release archive |

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Design Goals
- Predictable startup without system-wide installers.
- Isolated config so multiple copies do not clash.
- Optional modules only when the active profile asks for them.
- Clear upgrade path via full archives instead of in-place patchers.

## Operator Checklist
1. Download the archive from the release page.
2. Extract to a writable path you control.
3. Launch once and save a profile.
4. Optionally redirect cache for large libraries.
5. Keep the previous folder until the new build is confirmed.

## Notes for Lab Setups
- Prefer separate folders per student or per test run.
- Disable write access to the binary tree when policies require it.
- Collect logs only from the local `logs` directory.
- Do not mix profiles between major version lines without a backup.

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

`insightface` · `faceset-tool` · `guide-deepfacelab` · `setup-deepfacelab` · `deepfake-tool` · `deepfacelab-setup` · `faceswap-2026` · `deepfacelab-latest` · `deepfacelab-download` · `offline-training` · `face-swap` · `streaming-tool` · `realtime-faceswap` · `deepfacelab-portable` · `deepfacelab-2026` · `deepfacelab-x64` · `install-deepfacelab` · `webcam-pipeline` · `live-cam-2026` · `onnx-models`

### Topics
`guide-deepfacelab` · `setup-deepfacelab` · `deepfake-tool` · `deepfacelab-setup` · `faceswap-2026` · `deepfacelab-latest` · `deepfacelab-download`

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.
