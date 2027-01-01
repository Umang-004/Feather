# Runtime dependencies

Feather uses the operating system's rendering engine. The small archives do not include a complete web engine.

| Platform | Requirement | Included? |
|---|---|---|
| Windows x64 (v0.1, v0.4, v0.8.0 and v0.10.2) | WebView2Loader.dll | Yes, in ZIP |
| Windows x64 (v0.1, v0.4, v0.8.0 and v0.10.2) | Microsoft Edge WebView2 Evergreen Runtime | No |
| Linux x64 (v0.1) | GTK 3 | No |
| Linux x64 (v0.1) | WebKitGTK 4.1 and its runtime helpers | No |

## Windows

Install Microsoft's [Evergreen WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if needed. Extract the entire ZIP into one folder and keep the loader beside `feather.exe`. Close older Feather builds before running v0.10.2.

## Linux

The original v0.1 Linux package requires compatible GTK 3 and WebKitGTK 4.1 runtime libraries and a desktop session. Install the packages using your distribution's package manager, extract the archive, and run `./feather`. The original x86-64 build used Rust 1.93 and Ubuntu packages; older distributions may be incompatible. Linux startup was tested but live navigation was not.

No new Linux or macOS package is included in v0.4, v0.8.0 or v0.10.2. Rust/Cargo and native SDKs are build-time requirements, not required for running the prebuilt archives. This repository distributes prebuilt archives and documentation, not application source.
