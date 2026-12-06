---
'tauri-vscode': patch
---

Fix detection of npm projects: the extension read `package.json`'s `script` field instead of `scripts`, so npm projects with a `tauri` script were never detected and fell back to `cargo tauri` (or failed with "Couldn't detect package manager").
