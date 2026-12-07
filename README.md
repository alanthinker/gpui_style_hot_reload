
[中文翻译](https://github.com/alanthinker/gpui_style_hot_reload/blob/main/README-cn.md)

# About Hot Reloading Styles
This project is a demonstration.  
After running the program (`cargo run`), modify and save the `styles.pjson` file in the root directory. The updated styles will immediately be applied to the UI.  
However, I've only implemented the most commonly used styles. If you want to support additional styles, you can directly modify the source code—it's very straightforward.

# About Hot Reloading Layouts
I've also developed a hot-reload layout feature. However, considering that controlling layouts via JSON is less flexible and more restrictive compared to using Rust code, this approach is better-suited for specific scenarios only.

Main features implemented:
* Hot reloading of layouts
* Data binding to top-level fields of an entity
* Connecting backend Rust events
* Embedding UI components written in Rust code into the pjson layout files

How to run:  
(You must switch to the `examples/layout_demo` directory to run the example, as the file paths used are relative.)
```
cd examples/layout_demo
cargo run
```
Then modify either `layout.pjson` or `styles.pjson`, save the file, and observe the changes.

This project also provides the capability to convert pjson layout files into Rust source code for UI layout construction. This allows maximum flexibility after initially designing the page layout quickly.  
For specific conversion methods, please refer to the test case test_pjson_to_rust_code.

# Troubleshooting

## Red ERROR line on Windows when running `cargo run`

On Windows, `cargo run` may print, before the usual logs, an `ERROR` line containing
`HRESULT(0x887A002D)` (its message text follows your Windows display language), followed by:

```
WARN gpui::platform::windows::directx_devices: Failed to get DXGI debug interface. DirectX debugging features will be disabled.
```

This comes from gpui, not from this demo, and it is harmless. In debug builds gpui calls
`check_debug_layer_available()` in its `src/platform/windows/directx_devices.rs`, which asks
Windows for the optional DXGI debug interface. If that interface is not installed, Windows returns
`0x887A002D` (`DXGI_ERROR_SDK_COMPONENT_MISSING`); gpui logs the raw error, warns, and then
creates the device with debugging features disabled — the `INFO ... Using GPU: ...` and
`INFO ... Created device with Direct3D 11.1 feature level.` lines that follow show rendering
continues normally.

To make the message go away, either:

- run `cargo run --release`: gpui only probes for the debug interface in debug builds (the probe
  is behind `#[cfg(debug_assertions)]`), so the error disappears entirely; or
- install the "Graphics Tools" optional feature, which provides the DirectX debug layer:
  Settings → System → Optional features → "Add an optional feature" → search for *Graphics Tools*
  (on Windows 10 older than 22H2: Settings → Apps → Optional features).
