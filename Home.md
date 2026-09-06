dotnix is a Home Manager flake for a reproducible desktop environment on Linux and macOS. It pins nixpkgs and Home Manager 26.05, manages packages and shell/tool configuration, and exposes platform-specific configurations. Local packages fill gaps in nixpkgs with pinned upstream binaries or small wrappers.

See [[Getting Started]] for installation and [[Operations]] for maintenance.

## Quick Reference

- First macOS setup: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash`
- Existing Nix: `nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin` on Apple Silicon macOS.
- Apply: `just switch`; build: `just build`; inspect: `just show`; update inputs: `just update`.

The username is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), driving configuration names, home paths, CI, and bootstrap selection. Commands are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).
