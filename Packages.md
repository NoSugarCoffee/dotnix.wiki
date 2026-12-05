## Package Layout

Each directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. `home.nix` discovers those directories automatically, and each module can contribute packages, dotfiles, launchd or systemd services, activation hooks, and program configuration. The repository does not define package derivations; packages come from nixpkgs or the external overlays described in [[External Package Sources]].

The managed set is organized in the README by capability:

| Category | Examples | Platform scope |
|---|---|---|
| AI and terminal | Codex, Claude Code, Pi, Kitty, Zellij, ripgrep | Mostly cross-platform; agent availability follows the target system. |
| Development | Git, GitHub CLI, asdf, Python, Rust, Ruby, Android SDK, Just | Cross-platform tools plus macOS-only Colima and CocoaPods. |
| Desktop apps | Chrome, Cursor, OBS Studio, Pulsar, macOS utilities | Primarily macOS; Linux-only utilities include CopyQ. |
| Network and services | Clash Verge Rev, Tailscale, inetutils, Docker client | Tailscale uses the standalone app on macOS and CLI/daemon packages on Linux. |

`flake.nix` exposes Home Manager configurations for all three supported targets. Platform-specific modules use `lib.mkIf`, optional package attributes, and the selected package set to avoid installing software that the target cannot run.

On macOS, `home.nix` copies app bundles out of the Nix store into `~/Applications/Home Manager Apps`. Bundles containing `Contents/Library/SystemExtensions` are routed to `/Applications`, where macOS can activate their extensions; ownership is tracked by a bundle sentinel. The same activation also refreshes LaunchServices registrations.

[README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md) is the authoritative managed-package inventory. [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) implements automatic module discovery and macOS app placement.
