Local derivations fill gaps in nixpkgs, usually by repacking official binaries. The [package directory](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) contains the implementation and architecture-specific hashes.

| Package | Purpose | Platforms |
| --- | --- | --- |
| `agent-access` | Bitwarden agent credential broker | Linux, macOS |
| `albert-darwin` | Albert launcher repack | Apple Silicon macOS |
| `apm` | Microsoft Agent Package Manager | Linux, macOS |
| `ccstatusline` | Claude Code status-line formatter | Unix |
| `cida-darwin` | LLM translation and polishing utility | Apple Silicon macOS |
| `clash-verge-rev-darwin` | Clash Meta GUI | Intel and Apple Silicon macOS |
| `claude-desktop-darwin` | Claude desktop app repack | Intel and Apple Silicon macOS |
| `claude-session-registry` | Records Claude Code sessions and replays them into zellij | Unix |
| `ego-lite-darwin` | Chromium browser with agent automation CLI | Intel and Apple Silicon macOS |
| `jetbrains-air-darwin` | JetBrains Air | Apple Silicon macOS |
| `obs-studio-darwin` | OBS screen recording and streaming | Intel and Apple Silicon macOS |
| `orca-darwin` | ADE for parallel coding agents | Intel and Apple Silicon macOS |
| `pulsar-darwin` | Pulsar editor | Apple Silicon macOS |

The binary and DMG packages pin upstream URLs and hashes; most use `undmg` or a small install phase that preserves the application bundle. Linux binaries use patching hooks and runtime libraries where required. Updates normally change both the upstream version and architecture-specific hash.
