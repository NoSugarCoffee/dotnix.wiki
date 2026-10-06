## Package model

The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes the local derivations to Home Manager. Most Darwin GUI packages use undmg or archive extraction, copy the upstream app bundle unchanged, and declare binary-native provenance. Linux binary tarballs use autoPatchelfHook where required.

## Local package inventory

| Package | Platform | Purpose and notable behavior |
| --- | --- | --- |
| [agent-access](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/agent-access/default.nix) | Linux, Darwin | Bitwarden credential broker; official prebuilt release, with Linux runtime patching. |
| [albert-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/albert-darwin/default.nix) | Apple Silicon macOS | Unstable Albert repack with a source-layout compatibility patch. |
| [apm](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/apm/default.nix) | Linux, Darwin | Microsoft Agent Package Manager 0.31.0; bundled binary exposed as apm. |
| [ccstatusline](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ccstatusline/default.nix) | Unix | Prebuilt npm Claude Code status-line formatter wrapped as a command. |
| [cida-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/cida-darwin/default.nix) | Apple Silicon macOS | Cida 1.5.1; official notarized DMG repack for translation and text polishing. |
| [clash-verge-rev-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/clash-verge-rev-darwin/default.nix) | Intel and Apple Silicon macOS | Clash Verge Rev 2.5.7 from architecture-specific official DMGs. |
| [claude-desktop-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/claude-desktop-darwin/default.nix) | Intel and Apple Silicon macOS | Claude Desktop 0.14.10 from the official DMG. |
| [claude-session-registry](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/claude-session-registry/default.nix) | Unix | Installs the local registry and replay tools for Claude Code sessions. |
| [ego-lite-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ego-lite-darwin/default.nix) | Intel and Apple Silicon macOS | Ego Lite browser plus ego-browser; wrapper prefers writable app bundles so EgoUpdater can update the installed app. |
| [jetbrains-air-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/jetbrains-air-darwin/default.nix) | Apple Silicon macOS | JetBrains Air 262.579.44 preview DMG repack. |
| [obs-studio-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/obs-studio-darwin/default.nix) | Intel and Apple Silicon macOS | OBS Studio 32.2.2; the virtual camera cannot be installed from a Home Manager app link. |
| [orca-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/orca-darwin/default.nix) | Intel and Apple Silicon macOS | Orca 1.4.221, an official DMG for parallel coding agents. |
| [pulsar-darwin](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/pulsar-darwin/default.nix) | Apple Silicon macOS | Pulsar 1.132.1 from the official Silicon Mac archive. |

All Darwin derivations select hashes and downloads by host architecture. They do not patch, build, or re-sign the upstream application bundles unless their file explicitly documents a compatibility step.
