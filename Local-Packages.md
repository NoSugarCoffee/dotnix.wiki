## Purpose

The [`pkgs/`](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) directory fills gaps in nixpkgs and adapts upstream applications to the supported systems. `flake.nix` exposes these derivations through `localPackagesOverlay`, after which `home/home.nix` refers to them as ordinary packages.

## Repackaged Applications

Darwin derivations unpack pinned upstream artifacts into `Applications`: Clash Verge Rev, Claude Desktop, JetBrains Air, OBS Studio, Ping Island, and Pulsar. Albert is built from the unstable nixpkgs source with Darwin-specific adjustments. Platform metadata prevents unsupported targets from being selected.

Some packages carry integration fixes: Pulsar receives a wrapper for its bundle path, Albert is wrapped and re-signed after bundling, and Scroll Reverser removes AppleDouble files that would invalidate its macOS seal. OBS is copied intact, but its virtual-camera system extension cannot install from a Home Manager store-linked app.

## Command-Line Integrations

- `apm` installs the official Microsoft Agent Package Manager release and uses `autoPatchelfHook` on Linux.
- `translate-selection` reads stdin or the clipboard, normalizes terminal wrapping, detects CJK input, and translates between Chinese and English.
- `claude-session-registry` provides hooks that record live Claude conversations and a restore command that reopens them as Claude resume sessions in zellij tabs and kitty windows.

Upstream versions and content hashes live beside each derivation and should be updated together.
