# Feather 🪶

A lightweight native desktop browser written in Rust. Feather uses system webviews rather than bundling a full browser engine, keeping the download small and the native home screen responsive.

**v0.8.0 · Windows x64 preview**

[Download Windows v0.8.0](downloads/Feather-0.8.0-Windows-x64.zip) · [Changelog](CHANGELOG.md) · [Dependencies](DEPENDENCIES.md) · [SHA-256 checksums](SHA256SUMS)

## What's new in v0.8

| Feature | Description |
|---|---|
| Split placement | Right-click a background tab and select **Open beside current tab**; an existing split replaces the opposite pane without closing its tab. |
| Swap sides | Swap panes while retaining focus on the same page, or close the split without closing its tabs. |
| Workspace layouts | Each workspace remembers its own split divider position. |
| Session restoration | An opt-in setting restores workspaces, tabs, pinned groups, priorities, split pairs and active pane. |
| Lazy restoration | Only visible pages load initially. Hidden tabs wait until selected, even when marked High priority. |

### Restoring a session

Enable **⋯ → Restore previous session** to keep your workspace between launches. It is off by default. Feather saves eligible web addresses locally, including query strings and fragments, in an unencrypted session snapshot. It does not restore page contents, form data, playback position or back/forward history. Disabling restoration deletes the saved snapshot; bookmarks and engine profile data are separate.

### Improvements since v0.4

| Development milestone | Changes included in v0.8 |
|---|---|
| v0.5 | Per-origin Feather Shield with Balanced, Strict, Compatibility, temporary pause and off; ad/tracker filtering and cosmetic rules. |
| v0.6 | Private resident RAM reporting alongside summed working sets, better background-tab memory handling, less unnecessary repainting, Ctrl+A in address and floating search. |
| v0.7–0.7.2 | Dark menus, tab context actions, local bookmark/history suggestions, hover labels, direct tab priorities and fewer repeated On-demand confirmations. |

These intermediate versions were development milestones, not additional published releases. Feather Shield is a limited built-in filter, not an anonymity or comprehensive security tool. Strict filtering can break legitimate sites.

## Core features

- Native interface, vertical tabs, compact sidebar and workspaces.
- Pinned, duplicate and recently closed tabs; bookmarks and recent history.
- Address/search bar with DuckDuckGo and local suggestions; focus mode and resizable split view.
- On-demand system webviews, manual memory saver, tab priorities and resource panel.
- Compatible unpacked Chromium extensions on Windows, with individual priorities.
- Per-site Shield controls and bundled advertising/tracker filters on Windows.

| Resource mode | Behaviour for hidden Medium-priority tabs |
|---|---|
| Balanced | Requests suspension and lower memory usage when hidden and silent. |
| Feather Lite | Unloads hidden Medium tabs immediately; can interrupt media and lose unsaved page changes. |
| Performance | Keeps existing views loaded and requests resume. |

High and On-demand priorities retain their individual policies.

## Download and run

| Platform | Version | Download |
|---|---|---|
| Windows x64 | v0.8.0 | [Windows ZIP](downloads/Feather-0.8.0-Windows-x64.zip) |
| Windows x64 | v0.4 | [Windows preview](https://github.com/Umang-004/Feather/releases/tag/v0.4) |
| Windows / Linux x64 | v0.1 | [Original preview](https://github.com/Umang-004/Feather/releases/tag/v0.1) |

1. Download and extract the entire Windows ZIP.
2. Keep `WebView2Loader.dll` beside `feather.exe`.
3. Install [Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if needed.
4. Close older Feather instances first, since builds may share an engine profile. Run `feather.exe`.

The v0.8.0 archive is Windows-only. Earlier Linux v0.1 instructions are in [Dependencies](DEPENDENCIES.md). No matching Linux or macOS v0.8 package has been verified.

### Keyboard shortcuts (Windows)

| Shortcut | Action |
|---|---|
| Ctrl+T / Ctrl+W | Open / close tab |
| Ctrl+L / Ctrl+K | Address / floating search |
| Ctrl+A | Select all text in address or search |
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

The Windows x64 package is **294,482 bytes compressed** (294.5 KB); the executable and included loader total **590,448 bytes** extracted, excluding the installed WebView2 runtime.

| Scenario | v0.7.2 private / summed (MB) | v0.8.0 private / summed (MB) | v0.8 live views |
|---|---:|---:|---:|
| Native home | 1 / 14 | 1 / 14 | 0 |
| One local page | 74 / 350 | 74 / 349 | 1 |
| Two local pages | 89 / 420 | 82 / 411 | 2 |
| Home after closing both | 2 / 23 | 2 / 23 | 0 |
| Ten restored tabs, two visible | — | 88 / 412 | 2 |

Preliminary hidden-window samples, one run per version, 60 seconds per stage, separate WebView2 profiles and local fixtures. Private resident RAM counts exclusive resident pages; summed working sets may count shared pages multiple times. These are not general browsing or video memory guarantees. All eight hidden restored tabs made zero page requests in the test.

**Validation:** 19 unit tests and two isolated Windows integration runs passed, including split focus, swapping, session validation, save/load and deletion on opt-out. A full manual quit/relaunch, scaled/narrow display checks, repeated benchmarks and cross-platform testing remain open.

## Earlier interface previews

The following screenshots are from the published v0.4 build, not v0.8.

![Feather v0.4 native interface](assets/v0.4/home.png)

[Resource panel](assets/v0.4/resources.png) · [Privacy dialog](assets/v0.4/dialog.png) · [Original v0.1 home screen](assets/feather-v0.1-home.jpg)

## Status

Feather is an early preview. Private browsing, dedicated download/permission controls and wider compatibility checks are unfinished in v0.8. The original packaged build is preserved; the current development source is newer, so it is not presented as v0.8 source.
