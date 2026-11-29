# Tauri VS Code Extension

Visual Studio Code Extension that adds support to Tauri commands and `tauri.conf.json` JSON validation.

## Supported commands

It adds the `init`, `dev`, `build` and `build-debug` commands to the `Command Palette`.

## JSON validation

The extension reads the config schema from the project's `@tauri-apps/cli` package or the matching `tauri-build` release, so VS Code can display documentation and autocomplete. The v2 schema is published at [schema.tauri.app/config/2](https://schema.tauri.app/config/2).

# Contributing

Following [the official guide](https://code.visualstudio.com/api/get-started/your-first-extension), run `pnpm i` to install dependencies, `pnpm compile` to build your changes and press `F5` to open a new `Extension Development Host` window.
