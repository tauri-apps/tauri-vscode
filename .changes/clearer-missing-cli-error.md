---
'tauri-vscode': patch
---

Show a clearer error when the Tauri CLI is missing: Rust-only projects now get an `Install Tauri CLI` action that runs `cargo install tauri-cli`, Node projects are told to add `@tauri-apps/cli`, and the "Tauri project not found" message explains which folder to open.
