## Overview

The local overlay packages software that is missing from nixpkgs, needs a platform adaptation, or requires a small runtime wrapper. Most definitions pin upstream release artifacts with fixed hashes; application bundles are installed under `$out/Applications` for Home Manager to expose.

## Package Catalog

| Package | Platforms | Purpose and implementation |
|---|---|---|
| `agent-access` | Linux x86_64; macOS arm64/x86_64 | Bitwarden Agent Access CLI from official prebuilt releases; Linux binaries receive `autoPatchelfHook`. |
| `apm` | Linux x86_64; macOS arm64/x86_64 | Microsoft Agent Package Manager, installed from its official prebuilt release. |
| `ccstatusline` | Unix | Claude Code status-line formatter; wraps the dependency-free npm bundle with Node. |
| `claude-session-registry` | Unix | Records live Claude Code sessions and restores them as `claude --resume` tabs in zellij/kitty. |
| `translate-selection` | Linux and macOS | Translates stdin or the clipboard between Chinese and English; uses `pbpaste` on macOS and `xclip` on X11 Linux. |
| `albert-darwin` | macOS arm64 | Reuses nixpkgs Albert source with Darwin-specific Qt, install, and signing fixes; sourced from `nixpkgs-unstable`. |
| `clash-verge-rev-darwin` | macOS arm64/x86_64 | Repackages the official Clash Verge macOS DMG. |
| `claude-desktop-darwin` | macOS arm64/x86_64 | Repackages Anthropic’s universal Claude Desktop DMG. |
| `ego-lite-darwin` | macOS arm64/x86_64 | Repackages the official Ego Lite DMG and exposes its embedded `ego-browser` helper. |
| `jetbrains-air-darwin` | macOS arm64 | Repackages the JetBrains Air preview DMG. |
| `obs-studio-darwin` | macOS arm64/x86_64 | Repackages the official OBS DMG; the macOS virtual-camera extension is unavailable from a Home Manager app link. |
| `ping-island-darwin` | macOS arm64 | Installs the personal Ping Island release with zellij support. |
| `pulsar-darwin` | macOS arm64 | Repackages Pulsar and wraps its launcher with `PULSAR_PATH` so Home Manager’s app location is found. |

## Build and Runtime Notes

All package definitions live under [`pkgs/`](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs). The overlay is assembled in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and selected packages are added to [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).

The app repacks generally disable configure/build/fixup phases and copy the upstream bundle verbatim. Versioned URLs and hashes must be updated together when bumping releases. Packages using unversioned upstream URLs may require manual upstream inspection when checking for updates.

`ego-lite-darwin` is intentionally writable after activation: its `ego-browser` wrapper checks, in order, `~/Applications/Home Manager Apps/ego lite.app`, `~/Applications/ego lite.app`, `/Applications/ego lite.app`, and the store copy. This lets the installed app’s updater update the browser helper without leaving the CLI pinned to an older store bundle. See [`pkgs/ego-lite-darwin/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ego-lite-darwin/default.nix).
