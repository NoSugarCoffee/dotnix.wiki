The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes the derivations under `pkgs/`. Most package files repack upstream binaries with pinned versions and hashes; `claude-session-registry` and `translate-selection` are source-built local tools.

| Package | Purpose | Platforms |
|---|---|---|
| `agent-access` | Bitwarden agent credential broker | Linux and macOS |
| `apm` | Microsoft Agent Package Manager release binary | Linux and both macOS architectures |
| `claude-desktop-darwin` | Claude Desktop DMG repack | macOS |
| `clash-verge-rev-darwin` | Clash Meta GUI DMG repack | macOS |
| `jetbrains-air-darwin` | JetBrains Air preview DMG repack | Apple Silicon macOS |
| `obs-studio-darwin` | OBS Studio DMG repack | Intel and Apple Silicon macOS |
| `ping-island-darwin` | Personal Ping Island release with zellij support | Apple Silicon macOS |
| `pulsar-darwin` | Pulsar release zip repack with `PULSAR_PATH` wrapper | Apple Silicon macOS |
| `albert-darwin` | Albert macOS package | macOS |
| `claude-session-registry` | Records live Claude sessions and restores them into zellij tabs | Unix |
| `translate-selection` | Translates stdin or clipboard between Chinese and English | Unix |

## Packaging Notes

The macOS app packages install bundles below `$out/Applications` for Home Manager to link. OBS is copied without re-signing, but its virtual camera extension cannot install from a store-linked app. Scroll Reverser is overridden in the overlay to delete `._*` AppleDouble files so Gatekeeper accepts the bundle.

`translate-selection` reads stdin first and falls back to the clipboard, joins hard-wrapped lines, detects CJK characters to choose English or Chinese output, and behaves as a filter when not attached to a terminal. The session registry uses Claude Code hooks and direct paths to Claude, kitty, and zellij.
