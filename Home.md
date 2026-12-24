## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a Nix flake that applies a reproducible Home Manager environment to Linux and macOS. It manages packages, application bundles, shell configuration, developer tools, and selected agent settings from version-controlled Nix modules under `apps/`.

The flake targets `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The configured account is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); macOS bootstrap can rewrite it for a new machine.

## Quick Reference

- New macOS machine: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash`
- Apply the current platform: `just switch`
- Build without activation: `just build`
- Inspect generations: `just generations`
- Update inputs: `just update`
- Run tests and lint: `just test` and `just lint`

See [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) for recipes and [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md) for the managed-package catalog.
