Home Manager installs a shared set of agent tools, terminals, editors, version-control clients, runtimes, browsers, and utilities from nixpkgs and overlays. The authoritative package list is [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).

Shared packages include Codex, Claude Code, Pi, APM, Agent Access, Bitwarden CLI, ccstatusline, Paperclip when available, git/gh/glab, Docker client and Compose, `just`, Python with pip and IPython, IntelliJ IDEA, Cursor, asdf, pnpm, and the terminal stack of kitty, zellij, zoxide, and yazi.

Linux adds CopyQ, Clash Verge Rev, and OBS from nixpkgs. macOS adds Chrome, Clash Verge Rev, Maccy, Claude Desktop, macshot, Pulsar, Albert, Scroll Reverser, OBS, JetBrains Air, Ego Lite, Cida, Orca, and Colima. macOS applications are linked into Home Manager Apps; Colima starts a user VM at login.

## Local Packages

Local derivations are exposed through the overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Most macOS GUI packages preserve upstream binary bundles; Linux binary packages use `autoPatchelfHook` where required.

| Package | Platforms | Purpose and caveat |
| --- | --- | --- |
| `agent-access` | Linux, macOS | Bitwarden Agent Access credential broker; official binary. |
| `apm` | Linux, macOS | Microsoft Agent Package Manager; official binary. |
| `ccstatusline` | Unix | Claude Code status line from an npm bundle. |
| `claude-session-registry` | Unix | Records and restores Claude conversations in zellij/kitty. |
| `albert-darwin` | Apple Silicon | Builds Albert from unstable nixpkgs with Darwin patches and signing. |
| `cida-darwin` | Apple Silicon | Repackages the official Cida release zip. |
| `clash-verge-rev-darwin` | Intel, Apple Silicon | Repackages the official 2.5.6 DMG. |
| `claude-desktop-darwin` | Intel, Apple Silicon | Repackages the official universal DMG. |
| `ego-lite-darwin` | Intel, Apple Silicon | Repackages Ego Lite and exposes the bundle’s `ego-browser`; runtime lookup prefers writable installed copies. |
| `jetbrains-air-darwin` | Apple Silicon | Repackages the JetBrains Air preview DMG. |
| `obs-studio-darwin` | Intel, Apple Silicon | Repackages OBS; its virtual camera extension cannot install from a Home Manager app link. |
| `orca-darwin` | Intel, Apple Silicon | Repackages Orca 1.4.216 for parallel coding agents. |
| `pulsar-darwin` | Apple Silicon | Repackages Pulsar and wraps its launcher with `PULSAR_PATH`. |

All source files are under the [pkgs directory](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs).
