Every derivation below is registered by the local overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Most macOS applications are repacked from official DMGs or archives; hashes pin the fetched release and a mismatch is the upgrade signal.

| Package | Purpose and platform | Important caveat |
| --- | --- | --- |
| `agent-access` | Bitwarden Agent Access CLI; shared | Official prebuilt release. |
| `albert-darwin` | Albert launcher; macOS | Built from source against nixpkgs-unstable Qt6. |
| `apm` | Microsoft Agent Package Manager; shared | Official prebuilt release. |
| `ccstatusline` | Claude Code status line; shared | Prebuilt npm release. |
| `clash-verge-rev-darwin` | Clash Verge Rev; macOS | Official DMG repack. |
| `claude-desktop-darwin` | Claude Desktop; macOS | Universal official DMG repack. |
| `claude-session-registry` | Records and restores Claude sessions; Unix | Python helpers replay sessions into zellij and kitty. |
| `ego-lite-darwin` | Ego Lite and `ego-browser`; macOS | DMG version 0.5.0.28; wrapper prefers writable Home Manager or system app bundles so EgoUpdater updates are used. |
| `jetbrains-air-darwin` | JetBrains Air; macOS | Per-architecture preview DMGs. |
| `obs-studio-darwin` | OBS Studio; macOS | Virtual camera extension cannot install from a Home Manager app link. |
| `pi-coding-agent` | Pi coding-agent harness; shared | Prebuilt npm tarball with repaired workspace metadata. |
| `pi-desktop-darwin` | PI-Desktop; macOS | Official DMG repack, version 0.14.6. |
| `ping-island-darwin` | Ping Island menu-bar integration; macOS | Personal release with zellij support. |
| `pulsar-darwin` | Pulsar editor; macOS | Apple Silicon archive is packaged; add Intel data if needed. |
| `translate-selection` | Kitty overlay translation command; Unix | Uses translate-shell and platform hotkeys configured in Home Manager. |

The repackaged bundles are copied without generic patching when their notarization or runtime layout must remain intact. The [Ego Lite derivation](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/ego-lite-darwin/default.nix) is writable after Home Manager activation because its updater replaces the installed bundle in place; the `ego-browser` wrapper resolves that current bundle before falling back to the store copy.
