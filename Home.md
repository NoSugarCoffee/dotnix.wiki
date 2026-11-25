## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a Home Manager flake for a reproducible desktop environment on Linux and macOS. It combines packages, shell configuration, application settings, and activation tasks behind platform-specific configurations for `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

The account name is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). The macOS bootstrap script can rewrite that value in a temporary checkout for a new machine. Existing Nix installations can apply the matching Home Manager output directly; routine changes use `just switch`.

See [[Getting Started]] for installation and [[Operations]] for the command workflow.

## Quick Reference

| Task | Command |
| --- | --- |
| First switch on Linux | `nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"` |
| First switch on Apple Silicon | `nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"` |
| Apply daily changes | `just switch` |
| Build without switching | `just build` |
| Inspect outputs | `just show` |
| Update inputs | `just update` |
| Run tests | `just test` |

These recipes are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). macOS uncached downloads can be routed through Clash with `just nix-proxy`; that recipe requires sudo.
