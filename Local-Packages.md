## Package Inventory

Local derivations are exposed through the flake overlay and are primarily used by the Home Manager module. Binary repacks preserve upstream application bundles; they generally disable patching, building, and fixup.

| Package | Version | Platforms | Purpose |
|---|---:|---|---|
| agent-access | 0.11.0 | Linux, Darwin | Bitwarden credential broker from official releases |
| albert-darwin | unstable source | Apple Silicon macOS | Albert launcher with Darwin-specific source adjustments |
| apm | 0.31.0 | Linux, Darwin | Microsoft Agent Package Manager binary |
| ccstatusline | 2.2.29 | Unix | Claude Code status-line formatter from npm |
| cida | 1.4.0 | Apple Silicon macOS | Notarized text translation and polishing app |
| clash-verge-rev-darwin | 2.5.6 | Intel/Apple Silicon macOS | Official Clash Meta GUI DMG repack |
| claude-desktop-darwin | 0.14.10 | Intel/Apple Silicon macOS | Official Claude desktop DMG |
| claude-session-registry | local | Unix | Records Claude sessions and replays them into zellij tabs |
| ego-lite-darwin | 0.5.1.13 / 0.5.1.14 | Intel/Apple Silicon macOS | Ego Lite browser and ego-browser CLI |
| jetbrains-air-darwin | 262.579.44 | Apple Silicon macOS | JetBrains Air preview application |
| obs-studio-darwin | 32.2.2 | Intel/Apple Silicon macOS | Official OBS application DMG |
| orca-darwin | 1.4.218 | Intel/Apple Silicon macOS | Official Orca app for parallel coding agents |
| pulsar-darwin | 1.132.1 | Apple Silicon macOS | Official Pulsar editor archive |

Most packages fetch official tarballs, npm archives, DMGs, or ZIPs with pinned hashes and declare binary-native provenance. Darwin repacks use undmg where needed; Cida and JetBrains Air currently target Apple Silicon only. OBS’s virtual-camera extension cannot be installed from a Nix store app link.

Sources: [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs), [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).
