## Inventory

All local derivations live under `pkgs/` and are exposed through the flake overlay.

| Package | Platforms | Purpose and notable behavior |
|---|---|---|
| `agent-access` | Linux, macOS | Bitwarden Agent Access CLI from official prebuilt releases. |
| `albert-darwin` | Apple Silicon macOS | Darwin adaptation of Albert with source-layout and Qt dependency fixes. |
| `apm` | Linux, Intel/Apple Silicon macOS | Microsoft Agent Package Manager 0.31.0 from official prebuilt tarballs; Linux uses `autoPatchelfHook` and runtime libraries. |
| `ccstatusline` | Unix | Claude Code status-line formatter from a prebuilt npm release. |
| `clash-verge-rev-darwin` | Intel/Apple Silicon macOS | Official Clash Meta GUI DMG repack. |
| `claude-desktop-darwin` | Intel/Apple Silicon macOS | Official Claude Desktop DMG repack. |
| `claude-session-registry` | Unix | Records live Claude Code conversations and replays them into zellij tabs. |
| `ego-lite-darwin` | Intel/Apple Silicon macOS | Official Ego Lite DMG repack; exposes `ego-browser` and prefers writable installed bundles for updater compatibility. |
| `jetbrains-air-darwin` | Apple Silicon macOS | JetBrains Air preview DMG repack. |
| `obs-studio-darwin` | Intel/Apple Silicon macOS | Official OBS Studio DMG repack. |
| `pi-coding-agent` | Unix | Prebuilt npm bundle for the `pi` coding-agent harness. |
| `pi-desktop-darwin` | Intel/Apple Silicon macOS | PI-Desktop 0.14.8 official DMG repack; copies the unsigned app bundle verbatim without patching or fixup. |
| `ping-island-darwin` | Apple Silicon macOS | Personal Ping Island build with zellij session support. |
| `pulsar-darwin` | Apple Silicon macOS | Official Pulsar application repack. |
| `translate-selection` | Unix | Translates stdin or clipboard text between Chinese and English. |

Most binary application packages preserve upstream artifacts and record binary-native source provenance. Architecture-specific assets are selected from the host system and verified with fixed hashes.
