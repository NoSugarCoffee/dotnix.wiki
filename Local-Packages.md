## Package families

The local package set is exposed through the flake overlay and consumed by [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). Most entries are repackaged upstream binaries; Linux packages use native patching where needed, while macOS application bundles are copied without patching or fixup to preserve their upstream signing.

| Package | Purpose and platform |
| --- | --- |
| `agent-access` | Bitwarden Agent Access CLI/SDK; Linux and macOS. |
| `apm` | Microsoft Agent Package Manager; Linux and macOS. |
| `ccstatusline` | Claude Code status-line formatter from npm; Unix. |
| `claude-session-registry` | Records and replays Claude Code sessions in zellij; Unix. |
| `albert-darwin` | Albert launcher adapted from the unstable package; Apple Silicon macOS. |
| `cida-darwin` | Cida text translation and polishing app; Apple Silicon macOS. |
| `clash-verge-rev-darwin` | Clash Meta GUI; Intel and Apple Silicon macOS. |
| `claude-desktop-darwin` | Official Claude Desktop app; Intel and Apple Silicon macOS. |
| `ego-lite-darwin` | Ego Lite browser and `ego-browser` helper; Intel and Apple Silicon macOS. |
| `jetbrains-air-darwin` | JetBrains Air; Apple Silicon macOS. |
| `obs-studio-darwin` | OBS Studio; Intel and Apple Silicon macOS. |
| `orca-darwin` | Orca ADE for parallel coding agents, version 1.4.220; Intel and Apple Silicon macOS. |
| `pulsar-darwin` | Pulsar editor; Apple Silicon macOS. |

## Packaging conventions

Each package records its upstream URL, version or architecture-specific pins, hashes, license, and supported platforms in its derivation. DMG applications generally use `undmg` and install an `.app` bundle under `$out/Applications`; npm and tarball releases install their command-line entry points with wrappers or runtime libraries as required.

The Orca derivation fetches the architecture-specific official DMG, extracts it with `undmg`, and copies the application unchanged. Its source and release metadata are in [`pkgs/orca-darwin/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/orca-darwin/default.nix).
