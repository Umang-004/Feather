# Changelog

## v0.10.2 — Windows preview

- Experimental YouTube-specific filtering in Balanced and Strict for supported top-level pages.
- Compatibility, Pause and Off disable YouTube rules after reload; video stream hosts are not blocked.
- 22 unit tests passed and Windows smoke integration passed. Local test fixture coverage only; live YouTube effectiveness remains unverified.
- Original Windows x64 ZIP: 296,770 bytes; 603,248 bytes extracted excluding WebView2.

## v0.10.1 — Development milestone

- Redesigned Resources panel with separate private RAM and summed working set cards, individual statistics and current mode.
- Disable Free memory when no hidden loaded Medium tabs are eligible; memory policies unchanged.
- 21 tests passed.

## v0.10.0 — Development milestone

- Refreshed renderer-free native home screen and quick actions.
- Targeted native hover repaint improvements and smaller temporary paint buffers.
- Shield 2.0: 142 bundled ad/tracker domains, improved overlay filtering, iframe/popup protection and separate statistics.
- Pause/resume managed extensions; 1- or 10-minute on-demand activation and remaining-time display.
- Lower WebView2 memory targets for eligible tabs in Lite mode.
- 21 unit tests and Windows integration checks passed.

## v0.9.0 — Development milestone

- WebView2 Find and Downloads panels.
- Separate InPrivate windows, per-origin zoom and Settings.
- 20 unit tests and isolated Windows checks passed.

## v0.8.0 — Windows preview

- Open a background tab beside the current tab; replace a split pane without closing the displaced tab.
- Swap sides and preserve focus; close split while retaining tabs.
- Remember divider positions per workspace.
- Add optional, default-off session restoration, retaining tab order, pins, priorities, workspaces and split metadata.
- Restore visible pages only; hidden restored tabs stay unloaded until selected, even at High priority.
- 19 unit tests and two isolated Windows integration runs passed.
- Original Windows x64 ZIP: 294,482 bytes; no new Linux or macOS package.

Session restoration stores eligible browsing addresses locally in plaintext; turning it off deletes the snapshot. Full manual quit/relaunch, display-scaling tests and broader compatibility testing remain open.

## v0.7.2 — Development milestone

- Suppress repeated On-demand confirmation after two accepted warnings; persist the preference. Cancellation does not count.

## v0.7.1 — Development milestone

- Simplified tab priority menu with direct choices and a checkmark for the selected priority.

## v0.7 — Development milestone

- Native dark menus, anchored main menu and tab context actions.
- Local address suggestions from bookmarks/history and hover labels.

## v0.6 — Development milestone

- Private resident RAM reporting alongside summed working sets.
- Improved background-tab memory handling and reduced unnecessary redraws.
- Ctrl+A in address and floating search fields.

## v0.5 — Development milestone

- Per-origin Feather Shield settings: Balanced, Strict, Compatibility, temporary pause and off.
- Built-in ad/tracker filtering and cosmetic rules.

## v0.4 — Windows preview

- Integrated dark title bar and native window controls.
- Draggable tabs, collapsible pinned groups, audio and sleeping indicators.
- Address-bar privacy shield and bookmark button.
- Floating search (Ctrl+K); Focus mode (F11) with edge-hover controls.
- Dark confirmation dialogs.
- Resource panel with Lite, Balanced and Performance modes.
- 10 unit tests and Windows integration smoke test passed.

Windows interface update only. The original v0.4 Windows package is published; there is no new Linux or macOS release.

## v0.3 — Development milestone

- Feather app icon and website favicons.
- Built-in tracker blocking and global privacy controls.

## v0.2 — Development milestone

- Pinned, duplicate and recently closed tabs; persistent bookmarks, recent history.
- Workspaces and compact sidebar.
- Manual memory saver, resource priorities and Windows compatible unpacked extensions.

## v0.1 — Initial preview

- Native dark start screen, vertical tabs and collapsible sidebar.
- URL navigation, DuckDuckGo search, keyboard shortcuts and resizable split view.
- On-demand system web rendering.
- Original Windows and Linux x64 packages. Windows navigation and split rendering tested; Linux startup tested, live navigation unverified.
