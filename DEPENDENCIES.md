# Runtime dependencies

Feather's small archives rely on existing operating-system web engines; they do not contain a complete browser engine.

| Platform | Dependency | Included? |
|---|---|---|
| Windows x64 | WebView2Loader.dll | Yes, in ZIP |
| Windows x64 | Microsoft Edge WebView2 Evergreen Runtime | No |
| Linux x64 | GTK 3 | No |
| Linux x64 | WebKitGTK 4.1 and its runtime helpers | No |

## Windows

Install Microsoft's [Evergreen WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if it is not available already. Extract the entire ZIP into one folder before starting Feather.

## Linux

Install the compatible GTK 3 and WebKitGTK 4.1 runtime packages through your distribution's package manager (package names vary). A graphical desktop session and the WebKit helpers installed in their expected system locations are required. The archived x86-64 binary was built with Rust 1.93 and Ubuntu packages; older distributions may be incompatible. Original testing verified startup only.

macOS has no verified v0.1 package. Rust/Cargo and native SDKs are build-time requirements, not required to run the two archived binaries. The matching v0.1 source snapshot is unavailable.
