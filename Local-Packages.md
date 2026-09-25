## Overview

The flake exposes the packages in this directory through its `localPackagesOverlay`. Each derivation is then available to Home Manager as `pkgs.<name>`. Most macOS-only entries repack upstream DMGs or archives with pinned hashes; CLI entries either wrap a prebuilt release or build a small local utility.

```mermaid
flowchart LR
  A["pkgs derivation"] --> B["localPackagesOverlay"]
  B --> C["nixpkgs package set"]
  C --> D["home-manager packages"]
```

## Package Catalog

| Package | Version | Platforms | Purpose and implementation |
|---|---:|---|---|
| [agent-access](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/agent-access/default.nix) | 0.11.0 | Linux x86_64; macOS arm64/x86_64 | Bitwarden Agent Access `aac`; official prebuilt release, with Linux ELF patching. |
| [albert-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/albert-darwin/default.nix) | nixpkgs | macOS arm64 | Builds nixpkgs Albert from source with Darwin Qt/CMake fixes and app signing. |
| [apm](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/apm/default.nix) | 0.31.0 | Linux x86_64; macOS arm64/x86_64 | Microsoft Agent Package Manager; official prebuilt tarball. |
| [ccstatusline](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ccstatusline/default.nix) | 2.2.29 | Unix | Wraps the dependency-free npm bundle with Node. |
| [clash-verge-rev-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/clash-verge-rev-darwin/default.nix) | 2.5.5 | macOS arm64/x86_64 | Repackages the official Clash Meta GUI DMG. |
| [claude-desktop-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/claude-desktop-darwin/default.nix) | 0.14.10 | macOS arm64/x86_64 | Repackages Anthropic’s universal desktop app DMG. |
| [claude-session-registry](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/claude-session-registry/default.nix) | — | Unix | Provides Claude Code session record/restore commands for zellij. |
| [ego-lite-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ego-lite-darwin/default.nix) | 0.5.1.13 | macOS arm64/x86_64 | Repackages Ego Lite and exposes its bundled `ego-browser` helper. |
| [jetbrains-air-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/jetbrains-air-darwin/default.nix) | 262.579.44 | macOS arm64 | Repackages the JetBrains Air preview DMG. |
| [obs-studio-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/obs-studio-darwin/default.nix) | 32.2.2 | macOS arm64/x86_64 | Repackages the OBS app; the virtual-camera system extension is unavailable through Home Manager’s app link. |
| [pi-coding-agent](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/pi-coding-agent/default.nix) | 0.85.1 | Unix | Packages the prebuilt npm release and exposes `pi`. |
| [pi-desktop-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/pi-desktop-darwin/default.nix) | 0.14.8 | macOS arm64/x86_64 | Repackages the official PI-Desktop DMG. |
| [ping-island-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ping-island-darwin/default.nix) | 0.28.2-zellij2 | macOS arm64 | Repackages the personal Ping Island fork with zellij support. |
| [pulsar-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/pulsar-darwin/default.nix) | 1.132.1 | macOS arm64 | Repackages Pulsar’s Apple Silicon zip and sets `PULSAR_PATH` for Home Manager app locations. |
| [translate-selection](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/translate-selection/default.nix) | — | Unix | Translates stdin or clipboard text between Chinese and English; uses `pbpaste` on macOS and `xclip` on Linux. |

## Update and Runtime Notes

Pinned binary packages use `fetchurl` hashes, so upstream updates are detected as build failures until the version, URL, and hash are changed together. DMG and app packages generally copy bundles into `$out/Applications`.

Ego Lite is special: its updater modifies the installed app, so the `ego-browser` wrapper checks writable Home Manager and system app paths before the immutable store copy. This keeps the CLI aligned with the app that LaunchServices opens.

Local package definitions are registered in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix#L48-L76); package selection for each platform is handled in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix#L100-L140).
