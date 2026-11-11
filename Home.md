## Overview

dotnix is a reproducible [Home Manager](https://github.com/nix-community/home-manager) flake for personal Linux and macOS environments. It declares packages, shell setup, application configuration, launch agents, and maintenance tasks in version-controlled Nix modules.

Supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The account name is defined once in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); macOS bootstrap can rewrite it in a temporary source copy for the current user.

See [[Getting Started]] for installation and [[Operations]] for routine commands.

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Apply the current platform's Home Manager configuration. |
| `just build` | Build the activation package without changing the system. |
| `just generations` | List Home Manager generations. |
| `just show` | Show flake outputs. |
| `just update` | Update flake inputs. |
| `just test` | Run the Python test suite with CI-compatible tools. |
| `just nix-proxy` | Configure the macOS Nix daemon proxy; requires `sudo`. |

The recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). The macOS bootstrap entry point is [`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh).
