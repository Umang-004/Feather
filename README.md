# Feather 🪶

A lightweight native desktop browser written in Rust. Feather uses system webviews rather than bundling a complete browser engine, keeping the download small and the native home screen responsive.

**v0.4 · Windows x64 preview**

![Feather v0.4 native interface](assets/v0.4/home.png)

## What's new in v0.4

| Feature | Description |
|---|---|
| Redesigned window | Integrated dark title bar, native controls and more room for content |
| Improved sidebar | Drag to reorder, collapsible pinned tabs, audio and sleeping indicators |
| Address bar | Privacy shield, bookmark button and floating search (Ctrl+K) |
| Focus mode | F11 hides the browser chrome; move to the top edge to reveal controls |
| Resource panel | Memory snapshot, unloaded tabs, extensions and blocked requests |
| Memory modes | Feather Lite, Balanced and Performance profiles |
| Native dialogs | Dark confirmation and privacy dialogs |

![Feather v0.4 resource panel](assets/v0.4/resources.png)

### Resource modes

| Mode | Behaviour for hidden Medium-priority tabs |
|---|---|
| Balanced | Requests suspension when hidden and silent |
| Feather Lite | Unloads immediately; can interrupt media and lose unsaved page changes |
| Performance | Keeps existing views loaded and requests resume |

High and On-demand tab priorities retain their individual policies. The resource panel reports summed working sets, which may count shared memory more than once.

### Existing features

- Vertical tabs, collapsible sidebar, DuckDuckGo search and resizable split view.
- Pinned, duplicate and recently closed tabs, bookmarks, recent history and workspaces.
- Manual memory saver and tab priorities.
- Compatible unpacked Chromium extensions on Windows, with per-extension priorities.
- Site icons and a bundled tracker-blocking list with a global privacy toggle. Per-site protection is **not** a v0.4 feature.
- On-demand system webviews; native home screen does not need a live page renderer.

![Feather v0.4 privacy dialog](assets/v0.4/dialog.png)

## Download and run

| Platform | Version | Download |
|---|---|---|
| Windows x64 | v0.4 | [Windows ZIP](https://github.com/Umang-004/Feather/releases/download/v0.4/Feather-0.4-Windows-x64.zip) |
| Windows / Linux x64 | v0.1 | [Original preview](https://github.com/Umang-004/Feather/releases/tag/v0.1) |

1. Download and extract the Windows ZIP into a folder.
2. Keep `WebView2Loader.dll` next to `feather.exe`.
3. Install [Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if it is missing.
4. Close older Feather instances before launching the new version; builds may share an engine profile. Run `feather.exe`.

For Linux v0.1 instructions, see [Dependencies](DEPENDENCIES.md). The v0.4 interface changes target Windows; no new Linux or macOS binary is included.

### Keyboard shortcuts (Windows)

| Shortcut | Action |
|---|---|
| Ctrl+T / Ctrl+W | Open / close tab |
| Ctrl+L / Ctrl+K | Address / floating search |
| Ctrl+R | Reload |
| Ctrl+B | Toggle sidebar |
| Ctrl+Tab | Cycle tabs |
| Ctrl+Shift+P | Pin or unpin tab |
| Ctrl+Shift+K / Ctrl+Shift+T | Duplicate / reopen closed tab |
| Ctrl+D | Bookmark |
| Ctrl+\\ | Toggle split view |
| Ctrl+Shift+M | Resource panel |
| F11 | Focus mode |

## Performance

| Measurement | v0.4 Windows x64 |
|---|---:|
| Compressed package | 294,103 bytes |
| Executable | 390,144 bytes |
| Empty window working set | 13.23 MB |
| Empty window private commit | 1.87 MB |
| Unit tests | 10/10 passed |

These are original measured samples, not guarantees. The empty-window readings were taken on a hidden native home screen four seconds after launch, with no renderer children. A two-page smoke test reached 444.28 MB summed working sets across eight processes. Real sites require additional memory. The separately installed web engine is not included in the archive size.

## Status

Feather is an early preview, not a production-ready browser. Windows integration tests passed. The original v0.4 archive is preserved; matching source was not found, so newer code is not mislabelled as v0.4. Private browsing, full download/permission controls, session persistence and broader compatibility testing are unfinished.

[Release notes](https://github.com/Umang-004/Feather/releases/tag/v0.4) · [Changelog](CHANGELOG.md) · [Dependencies](DEPENDENCIES.md) · [SHA-256 checksums](SHA256SUMS)
