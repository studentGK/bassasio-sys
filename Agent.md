# bassasio-sys - AI Agent Guidelines

## Crate Overview
`bassasio-sys` provides raw unsafe Rust FFI bindings for the Un4seen BASSASIO library (`bassasio.dll` / `libbassasio.so`). It depends on the base BASS library.

## Generation and Maintenance
- This crate is generated using `bindgen` from the official `bassasio.h` header file.
- **Do not manually edit** the generated bindings unless addressing specific cross-platform FFI type issues.
- When updating, regenerate via the `build.rs` script.

## Critical Considerations for ASIO Integration
- **Thread Locality (COM)**: ASIO drivers often rely on COM (Component Object Model) on Windows. Ensure proper STA/MTA initialization (`CoInitialize(Ex)`) in the threads interacting with these bindings. Device enumeration often requires background threads to avoid clashing with UI thread requirements (e.g., `winit` requiring STA).
- **Driver Exclusivity**: ASIO drivers typically demand exclusive access to the hardware.
- **Error Handling**: `BASS_ASIO_ErrorGetCode` should be used to check failures. `BASS_ERROR_ALREADY` is 14 (18 is `BASS_ERROR_NOCHAN`). `BASS_ASIO_Start` returning ALREADY can be treated as success, but ALREADY from `BASS_ASIO_Init` should be an error: a second owner of the device would free it under the first.
- **Callbacks**: ASIO heavily relies on C-style function pointers (`ASIOPROC`). Ensure context pointers (`user: *mut c_void`) passed to these callbacks are correctly managed regarding ownership, lifetimes, and thread safety (`Send`/`Sync`).
- **Resource Cleanup**: Always call `BASS_ASIO_Free()` when finished with a device, preferably in a Rust `Drop` implementation to prevent driver locks upon unexpected application termination.
