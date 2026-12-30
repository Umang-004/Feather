# Feather 🪶

A small, native desktop browser written in Rust. Feather uses the operating system's web rendering engine and starts it only when a page needs it, keeping the native start screen light.

**v0.1 · Early preview · Windows and Linux x64**

## Preview

![Feather v0.1 native home screen](assets/feather-v0.1-home.jpg)

Captured from the original Windows v0.1 executable.

## Features

| Feature | What it does |
|---|---|
| Native dark interface | Lightweight desktop shell without a separate UI web renderer |
| Vertical tabs | Navigate between open pages in a collapsible sidebar |
| Address bar | Enter URLs or search with DuckDuckGo |
| Split view | Open two pages side by side with a resizable divider |
| Keyboard shortcuts | Open, close and switch tabs; focus the address bar and reload |
| On-demand rendering | Initialise the system webview when a website is opened |

## Getting started

Download the original [v0.1 preview](https://github.com/Umang-004/Feather/releases/tag/v0.1).

| Platform | Archive | Runtime |
|---|---|---|
| Windows x64 | Feather-Windows-x64.zip | Microsoft Edge WebView2 Evergreen |
| Linux x64 | Feather-Linux-x64.tar.gz | GTK 3 and WebKitGTK 4.1 |

**Windows:** Extract the ZIP, keep `WebView2Loader.dll` beside `feather.exe`, install the [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if missing, then launch `feather.exe`.

**Linux:** Extract the tar archive and run `./feather` from a graphical desktop session with compatible GTK 3 and WebKitGTK 4.1 libraries. See [dependencies](DEPENDENCIES.md) for details.

## Performance

| Measurement | Windows x64 | Linux x64 |
|---|---:|---:|
| Compressed package | 235,573 bytes | 145,298 bytes |
| Executable | 293,888 bytes | 307,992 bytes |
| Empty-screen memory (sample) | 16.81 MB working set | 41.00 MB RSS |

These are recorded prototype measurements, not guaranteed limits. The Windows idle sample used an earlier near-identical build with no renderer children. The system rendering engines are separately installed; loaded websites use additional memory. Two local Windows test pages used 194.49 MB private commit.

## Status and limitations

- Windows navigation and split rendering passed the original integration tests; Linux startup was checked, but live Linux navigation was not verified.
- macOS is not included in this release.
- This is a development preview. Tab sessions are in memory only; private windows, full permission/download controls, and broad compatibility testing are unfinished. Don't depend on this build for sensitive browsing.
- The original v0.1 source snapshot is not available; the release preserves the original binary packages rather than mislabelling later source.

[Dependencies](DEPENDENCIES.md) · [Changelog](CHANGELOG.md) · [SHA-256 checksums](SHA256SUMS)
