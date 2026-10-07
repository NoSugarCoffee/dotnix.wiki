The [`pkgs/`](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) tree supplies packages missing from nixpkgs or requiring platform-specific repacks. Binary packages pin upstream assets with hashes; most macOS packages unpack an official DMG or ZIP and copy the app bundle without rebuilding it.

## Package catalog

| Package | Purpose and provenance | Platforms / caveats |
| --- | --- | --- |
| [`agent-access`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/agent-access/default.nix) | Bitwarden Agent Access CLI 0.11.0. | Linux x86_64 and both Darwin architectures; Linux uses `autoPatchelfHook`. |
| [`albert-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/albert-darwin/default.nix) | Albert built from unstable nixpkgs with Darwin Qt and bundle fixes. | Apple Silicon; manually wraps and re-signs the app. |
| [`apm`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/apm/default.nix) | Microsoft Agent Package Manager 0.31.0 from official tarballs. | Linux x86_64 and both Darwin architectures; Linux gets runtime patching. |
| [`ccstatusline`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ccstatusline/default.nix) | Prebuilt npm status-line bundle wrapped with Node. | Unix platforms. |
| [`cida-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/cida-darwin/default.nix) | Cida 1.5.1/211 from the official notarized DMG. | Apple Silicon; app copied unchanged. |
| [`clash-verge-rev-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/clash-verge-rev-darwin/default.nix) | Clash Meta GUI 2.5.7 from architecture-specific DMGs. | Both Darwin architectures; `undmg`, no app fixup. |
| [`claude-desktop-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/claude-desktop-darwin/default.nix) | Official Claude Desktop macOS app repack. | Both Darwin architectures; universal hash-pinned DMG. |
| [`claude-session-registry`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/claude-session-registry/default.nix) | Hooks and commands that record and restore Claude conversations in zellij. | Unix platforms; direct Claude, kitty, and zellij paths. |
| [`ego-lite-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ego-lite-darwin/default.nix) | Ego Lite 0.5.1.13 DMG repack with `ego-browser`. | Both Darwin architectures; prefers writable app bundles for EgoUpdater. |
| [`jetbrains-air-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/jetbrains-air-darwin/default.nix) | JetBrains Air 262.579.44 preview DMG. | Apple Silicon only. |
| [`obs-studio-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/obs-studio-darwin/default.nix) | OBS Studio 32.2.2 from official DMGs. | Both Darwin architectures; virtual camera cannot install through a Home Manager app link. |
| [`orca-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/orca-darwin/default.nix) | Orca 1.4.222 for parallel coding agents from official DMGs. | Both Darwin architectures; `undmg`, binary app bundle preserved. |
| [`pulsar-darwin`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/pulsar-darwin/default.nix) | Pulsar 1.132.1 from the official release ZIP. | Apple Silicon; wrapper sets `PULSAR_PATH`. |

## Overlay integration

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes these derivations through `localPackagesOverlay`. [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) installs shared CLIs everywhere, Linux-native alternatives on Linux, and Darwin repacks on macOS. Platform metadata prevents unsupported packages from entering a target.
