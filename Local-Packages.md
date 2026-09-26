## Local Derivations

The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes these derivations under the package names consumed by Home Manager. Most desktop applications are repacked from official upstream archives without rebuilding their contents.

| Package | Platform | Purpose and implementation |
|---|---|---|
| `agent-access` | Linux, macOS | Bitwarden Agent Access CLI from an official prebuilt release. |
| `albert-darwin` | macOS | Albert launcher, built from source against nixpkgs Qt 6. |
| `apm` | Linux, macOS | Microsoft Agent Package Manager 0.31.0 from official tarballs; Linux uses `autoPatchelfHook`. |
| `ccstatusline` | Linux, macOS | Claude Code status-line formatter from the published npm bundle. |
| `cida-darwin` | macOS | CIDA text translation and polishing app from its official notarized release zip. |
| `clash-verge-rev-darwin` | macOS | Clash Meta GUI 2.5.6 from official architecture-specific DMGs. |
| `claude-desktop-darwin` | macOS | Claude Desktop repacked from the official DMG. |
| `claude-session-registry` | Linux, macOS | Local Python utilities that record and restore Claude Code sessions into zellij and kitty. |
| `ego-lite-darwin` | macOS | Ego Lite from the official DMG; its browser wrapper prefers a writable installed app so EgoUpdater can replace it. |
| `jetbrains-air-darwin` | macOS | JetBrains Air repacked from the official preview DMG. |
| `obs-studio-darwin` | macOS | OBS Studio repacked from the official DMG; its virtual-camera extension cannot be installed from a store-linked app. |
| `orca-darwin` | macOS | Orca 1.4.212, an ADE for parallel coding agents, from the official arm64/x64 DMGs. |
| `pi-coding-agent` | Linux, macOS | Pi coding-agent npm tarball, built with `buildNpmPackage` and repaired workspace metadata. |
| `pi-desktop-darwin` | macOS | PI-Desktop from official arm64/x64 DMGs, copied without patching or fixup. |
| `ping-island-darwin` | macOS | Personal Ping Island fork with zellij support. |
| `pulsar-darwin` | macOS | Pulsar editor repacked from the official prebuilt archive. |

The package files under [`pkgs/`](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) pin upstream versions and hashes. DMG and archive repacks use `undmg` or archive extraction and preserve upstream application bundles; binary-native packages are marked with their source provenance. `orca` is installed only on Darwin through the `pkgs.orca-darwin` entry in `home/home.nix`.
