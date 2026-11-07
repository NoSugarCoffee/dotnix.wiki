## Overview

dotnix is a declarative [Home Manager](https://github.com/nix-community/home-manager) flake for a reproducible Linux and macOS home environment. It manages packages, shell configuration, application settings, desktop applications, launch agents, and activation-time integration from one version-controlled repository. The configuration follows the pinned nixpkgs and Home Manager 26.05 branches and exposes platform-specific home configurations.

The supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. The configured account name is defined once in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); the macOS bootstrap can rewrite it in a temporary source copy for the current user.

See [[Getting Started]] for installation and [[Operations]] for routine commands. The managed package inventory is summarized in [[Packages]].

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current platform configuration. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just update` | Update flake inputs. |
| `just show` | Inspect flake outputs. |
| `just test` | Run the Python tests with the CI toolchain. |
| `just nix-proxy` | Configure the macOS Nix daemon proxy; requires `sudo`. |

The recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). For a new Mac, use the bootstrap command documented in [[Getting Started]].
