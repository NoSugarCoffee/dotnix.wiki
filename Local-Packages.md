## Local package catalog

All local derivations are under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs). Most upstream application packages are repacked from official prebuilt archives because they are absent from nixpkgs.

| Package | Purpose | Platform / source |
|---|---|---|
| `agent-access` | Bitwarden agent credential broker | Official release binary; all systems |
| `apm` | Agent package manager | Official release binary; all systems |
| `ccstatusline` | Claude Code status line | Published npm bundle; all systems |
| `claude-session-registry` | Records and restores Claude sessions | Local Python/Unix tooling |
| `translate-selection` | Kitty overlay translation helper | Local wrapper around translate-shell |
| `pi-coding-agent` | Pi coding-agent harness | Published npm tarball; all systems |
| `pi-desktop-darwin` | Local-first desktop workspace for coding agents | PI-Desktop 0.14.6 DMG; macOS |
| `ego-lite-darwin` | Ego Lite browser and `ego-browser` CLI | Official DMG; macOS |
| `albert-darwin` | Albert launcher | Upstream source; macOS |
| `clash-verge-rev-darwin` | Clash Verge Rev | Official DMG; macOS |
| `claude-desktop-darwin` | Claude Desktop | Official DMG; macOS |
| `jetbrains-air-darwin` | JetBrains Air | Official preview DMG; macOS |
| `obs-studio-darwin` | OBS Studio | Official DMG; macOS |
| `ping-island-darwin` | Ping Island menu-bar app | Personal fork release; macOS |
| `pulsar-darwin` | Pulsar editor | Official archive; macOS |

The macOS repacks copy application bundles into `/Applications` beneath the Nix store output. PI-Desktop ships unsigned prebuilt bundles and is copied verbatim; it has no notarization seal to preserve. Package hashes and versions are pinned in each derivation.
