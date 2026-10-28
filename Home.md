## Overview

`dotnix` is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, shell configuration, desktop applications, launch agents, and selected tool settings as code, using nixpkgs/Home Manager 26.05.

The supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. A macOS bootstrap can install Determinate Nix, configure caches and proxy behavior, and apply the matching Home Manager configuration without first cloning the repository.

See [[Getting Started]] for installation and [[Operations]] for the normal maintenance workflow.

## Quick Reference

| Goal | Command |
|---|---|
| Apply the current configuration | `just switch` |
| Build without activating | `just build` |
| Inspect generations | `just generations` |
| Inspect flake outputs | `just show` |
| Update inputs | `just update` |
| Run tests | `just test` |
| Configure the macOS Nix daemon proxy | `just nix-proxy` |

The [README](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md) contains the managed-package inventory and machine-specific notes. The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) defines the commands.
