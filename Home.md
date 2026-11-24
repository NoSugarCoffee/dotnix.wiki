## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a pinned Home Manager flake for reproducible personal environments on Linux and macOS. It manages packages, shell configuration, application settings, launch agents, Nix maintenance, and selected agent tooling.

The supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The account name is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); bootstrap can rewrite it in a temporary source copy for a new Mac.

See [[Getting Started]] for installation and [[Operations]] for routine commands.

## Quick Reference

- New macOS machine: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash`
- Existing Nix installation: `nix run .#home-manager -- switch --flake .#$(nix eval --raw .#username)-<system>`
- Daily application: `just switch`
- Build without activation: `just build`
- Run tests: `just test`
- Inspect outputs: `just show`
- Update inputs: `just update`

The command recipes are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). First-switch and proxy behavior are documented in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).
