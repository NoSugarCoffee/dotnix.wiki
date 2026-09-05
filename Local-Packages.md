Local packages are exposed through the overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Most are pinned repacks of upstream binaries; the session registry and translation utility are built from local source.

| Package | Platforms | Purpose |
| --- | --- | --- |
| agent-access | Linux, macOS | Bitwarden Agent Access CLI, official release binary |
| apm | Linux, macOS | Microsoft Agent Package Manager, official release binary |
| ccstatusline | Unix | Claude Code status-line formatter, npm bundle wrapped with Node |
| claude-session-registry | Unix | Records live Claude sessions and restores them in zellij and kitty |
| translate-selection | Unix | Chinese/English translation filter with clipboard fallback |
| albert-darwin | Apple Silicon macOS | Albert built from nixpkgs-unstable sources with macOS fixes |
| clash-verge-rev-darwin | Intel/Apple Silicon macOS | Official Clash Meta GUI DMG |
| claude-desktop-darwin | Intel/Apple Silicon macOS | Official Claude Desktop DMG |
| jetbrains-air-darwin | Apple Silicon macOS | Official JetBrains Air preview DMG |
| obs-studio-darwin | Intel/Apple Silicon macOS | Official OBS Studio DMG |
| ping-island-darwin | Apple Silicon macOS | Personal Ping Island release with zellij support |
| pulsar-darwin | Apple Silicon macOS | Official Pulsar release zip with a wrapped launcher |

Binary packages pin versions and hashes in their derivations. Linux binaries use `autoPatchelfHook` and runtime libraries where required. macOS app repacks preserve or repair app layout and signing as needed; OBS's virtual-camera extension cannot install from a Home Manager-linked store app. See the individual [package sources](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs).
