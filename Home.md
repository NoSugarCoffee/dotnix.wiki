## Overview

`dotnix` is a pinned Nix flake that applies a reproducible Home Manager environment to Linux and macOS. It manages packages, shell configuration, application bundles, and selected agent settings from one checkout.

Supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The account name is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); the macOS bootstrap can inject the current account into a temporary copy.

Start with [[Getting Started]] and use [[Operations]] for routine changes.

## Quick Reference

- New macOS machine: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash`
- Existing Nix installation: `nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-<system>"`
- Daily application: `just switch`
- Build without activation: `just build`
- Run tests: `just test`

The commands are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). Package and platform details are listed in [[Packages]].
