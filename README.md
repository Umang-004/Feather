# Feather 🪶

A lightweight native desktop browser written in Rust. Feather uses system webviews instead of bundling a full browser engine, keeping the download small and delaying page-renderer startup until needed.

**v0.10.2 · Windows x64 preview**

[Download Windows v0.10.2](downloads/Feather-0.10.2-Windows-x64.zip) · [Changelog](CHANGELOG.md) · [Dependencies](DEPENDENCIES.md) · [SHA-256 checksums](SHA256SUMS)

![Feather native home screen, v0.10.0](assets/v0.10.0/home.png)

## What's new

| Version | Highlights |
|---|---|
| **v0.10.2** | Experimental YouTube ad filtering in Balanced and Strict, with a targeted local-player test. |
| v0.10.1 | Redesigned Resources panel: separate memory cards, individual stats, highlighted mode and a Free memory button that is disabled when no eligible tabs can be unloaded. |
| v0.10.0 | Refreshed native home screen, Shield 2.0, expanded bundled filter lists, extension pause/resume and 1- or 10-minute activation, smaller repaint regions and refined memory targets. |
| v0.9.0 | Private windows, native Downloads, Find in page, per-site zoom and Settings. |
| v0.8.0 | Split placement and swapping, per-workspace dividers, optional session restore with lazy background loading. |

v0.9.0, v0.10.0 and v0.10.1 are development milestones; the current public package is v0.10.2.

## Feather Shield

Shield 2.0 uses a bundled list of 83 advertising and 59 tracker domains, selected cosmetic rules, and additional frame/popup handling. Each site setting is scoped to its scheme, host and port.

| Mode | Behaviour |
|---|---|
| Balanced | Default ad/tracker filtering and common cosmetic rules. |
| Strict | Additional script and overlay filtering; may break legitimate sites. |
| Compatibility | Allows known advertising resources and disables cosmetic filters, while retaining known tracker blocking. |
| Pause 10 min | Temporarily suspends filtering for the current origin. |
| Off for site | Disables site-specific Feather filtering until changed. |

v0.10.2 adds experimental YouTube-specific filtering for supported top-level pages, without blocking video-stream hosts. Compatibility, Pause and Off disable it on that origin after reload. Some ads may still play, including unskippable and in-stream ads. Local WebView2 fixtures were tested; live YouTube coverage and performance are not verified. Feather's filter is limited and is not an anonymity or comprehensive security tool.

![Feather Shield, v0.10.0 local test](assets/v0.10.0/shield.png)

## Everyday browsing

- Vertical tabs, compact sidebar, pinned groups, local address suggestions, bookmarks and recent history.
- Workspaces, resizable split view, side swapping and active-pane navigation.
- Optional session restoration: tabs, pins, priorities, workspace layouts and split pairs; only the visible page or pair loads initially.
- Separate private windows using WebView2 InPrivate mode, with session restoration and extensions disabled.
- WebView2 native downloads and find panels, per-origin zoom, and Settings.
- Compatible unpacked Chromium extensions on Windows, with per-extension priorities and timed activation.

Session restore is off by default. If enabled, eligible web addresses (including query strings and fragments) are saved locally in plaintext. Form contents and playback state are not restored. Disable restore to delete the saved snapshot. Private windows do not hide network traffic or erase downloaded files.

[Settings preview (v0.9.0)](assets/v0.9.0/settings.png)

## Resource management

| Mode | Hidden Medium-priority tabs |
|---|---|
| Balanced | Requests suspension and a lower memory target for hidden, silent tabs. |
| Feather Lite | Unloads immediately, including playing media; unsaved changes can be lost. |
| Performance | Keeps existing views loaded and requests resume. |

High and On-demand priorities retain their individual policies. Free memory excludes visible panes and is only available when eligible hidden Medium tabs exist. Private RAM shows exclusive resident memory where available; summed working sets may include shared memory multiple times.

![Resources panel example values, v0.10.1](assets/v0.10.1/resources.png)

## Download and run

| Platform | Version | Download |
|---|---|---|
| Windows x64 | **v0.10.2** | [Windows ZIP](downloads/Feather-0.10.2-Windows-x64.zip) |
| Windows x64 | v0.8.0 | [Windows ZIP](downloads/Feather-0.8.0-Windows-x64.zip) |
| Windows x64 | v0.4 | [Windows preview](https://github.com/Umang-004/Feather/releases/tag/v0.4) |
| Windows / Linux x64 | v0.1 | [Original preview](https://github.com/Umang-004/Feather/releases/tag/v0.1) |

1. Download and extract the Windows ZIP.
2. Keep `WebView2Loader.dll` beside `feather.exe`.
3. Install [Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if missing.
4. Close older Feather instances because builds may share an engine profile, then run `feather.exe`.

The v0.10.2 preview is Windows-only. Earlier Linux v0.1 setup remains in [Dependencies](DEPENDENCIES.md); there is no verified new Linux or macOS package.

### Keyboard shortcuts (Windows)

| Shortcut | Action |
|---|---|
| Ctrl+T / Ctrl+W | Open / close tab |
| Ctrl+L / Ctrl+K | Address / floating search |
| Ctrl+A | Select all address or search text |
| Ctrl+R / Ctrl+B | Reload / toggle sidebar |
| Ctrl+Tab | Cycle tabs |
| Ctrl+Shift+P | Pin / unpin |
| Ctrl+Shift+K / Ctrl+Shift+T | Duplicate / reopen closed tab |
| Ctrl+D | Bookmark |
| Ctrl+\\ | Toggle split view |
| Ctrl+Shift+M / F11 | Resources / Focus mode |
| Ctrl+, | Settings |
| Ctrl+F / Ctrl+J | Find / Downloads (loaded page) |
| Ctrl+Shift+N | Private window |
| Ctrl++ / Ctrl+- / Ctrl+0 | Zoom in / out / reset |

## Size and testing

| Measurement | v0.10.2 Windows x64 |
|---|---:|
| Compressed ZIP | 296,770 bytes |
| Executable | 442,368 bytes |
| Extracted files, including loader | 603,248 bytes |
| Unit tests | 22/22 passed |

The original archive was verified against its packaged executable and loader. An isolated Windows integration run passed, covering Shield, icons, workspaces, split view, session restoration, extensions, focus, Resources, zoom, Settings, Downloads, Find and private profiles.

### Earlier memory samples (v0.10.0)

| Scenario | v0.9.0 private / summed (MB) | v0.10.0 Balanced | v0.10.0 Lite |
|---|---:|---:|---:|
| Native home | 1 / 14 | 1 / 13 | 1 / 13 |
| Local page | 74 / 394 | 78 / 399 | 74 / 387 |
| Split | 90 / 456 | 93 / 470 | 91 / 447 |
| Home after closing both | 2 / 23 | 2 / 23 | 2 / 23 |
| Ten restored tabs, two visible | 88 / 463 | 89 / 464 | 90 / 465 |

Single hidden-window runs using local fixtures and 12-second stages. These measurements are from earlier builds, not v0.10.2 benchmarks or guarantees for real browsing. The WebView2 runtime is separate from the download.

## Status

Feather remains a preview. Cross-platform parity, comprehensive permission and download controls, accessibility and broader website compatibility need more testing. The repository distributes packaged builds and documentation; it does not currently include application source.

[Earlier v0.4 interface](assets/v0.4/home.png) · [Original v0.1 home screen](assets/feather-v0.1-home.jpg)
