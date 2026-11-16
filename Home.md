## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a Nix flake that applies a reproducible Home Manager environment across Linux and macOS. It manages packages, shell configuration, application settings, launch agents, and activation-time integration from one version-controlled configuration.

The flake targets `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The account name is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); the macOS bootstrap script can inject the current account into a temporary source copy.

Start with [[Getting Started]] for installation, then use [[Operations]] for routine switches and builds. [[Packages]] summarizes what the modules install.

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current platform configuration |
| `just build` | Build the activation package without changing the system |
| `just generations` | List Home Manager generations |
| `just update` | Update flake inputs |
| `just show` | Inspect flake outputs |
| `just test` | Run the Python activation tests with CI-compatible tools |
| `just nix-proxy` | Configure the macOS Nix daemon proxy; requires `sudo` |

The command definitions live in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). The main Home Manager module is [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
