## Overlay package inventory

| Package | Platform | Purpose |
|---|---|---|
| `agent-access` | All | Official prebuilt Bitwarden credential broker. |
| `albert-darwin` | macOS | Albert launcher with unstable-compatible local patches. |
| `apm` | All | Official prebuilt Agent Package Manager. |
| `ccstatusline` | All | Prebuilt npm Claude Code status line. |
| `clash-verge-rev-darwin` | macOS | Official Clash Verge Rev DMG repack. |
| `claude-desktop-darwin` | macOS | Official Claude Desktop DMG repack. |
| `claude-session-registry` | All | Python session recorder/replay helper for zellij and kitty. |
| `ego-lite-darwin` | macOS | Official DMG repack, arm64 `0.5.0.32` and x64 `0.5.0.33`. |
| `jetbrains-air-darwin` | macOS | Official preview DMG repack. |
| `obs-studio-darwin` | macOS | Official OBS DMG repack preserving virtual-camera requirements. |
| `pi-coding-agent` | All | Prebuilt Pi npm bundle. |
| `pi-desktop-darwin` | macOS | Official PI-Desktop DMG copied without fixup. |
| `ping-island-darwin` | macOS | Personal Ping Island fork for session integration. |
| `pulsar-darwin` | macOS | Official prebuilt Pulsar archive repack. |
| `translate-selection` | All | Local translate-shell selection wrapper. |

## Ego Lite runtime behavior

The `ego-browser` helper is embedded in the notarized app. The package copies the bundle and installs a wrapper that searches writable Home Manager and system app locations before the store fallback. EgoUpdater can therefore update the app the helper drives while the derivation retains a declarative fallback.
