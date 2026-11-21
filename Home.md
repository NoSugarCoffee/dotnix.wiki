## Overview

dotnix is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, shell configuration, dotfiles, and agent settings in one version-controlled configuration, pinned to nixpkgs and Home Manager 26.05.

Supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The default account is declared once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); the macOS bootstrap can rewrite it in a temporary source copy for the current user.

Start with [[Getting Started]] and use [[Operations]] for the normal build and switch cycle.

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Apply the Home Manager configuration for the current platform. |
| `just build` | Build the activation package without changing the live profile. |
| `just generations` | List Home Manager generations. |
| `just show` | Inspect flake outputs. |
| `just update` | Update all flake inputs. |
| `just test` | Run the Python test suite with CI-compatible tools. |

The recipes are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). `just nix-proxy` changes the macOS Nix daemon configuration and requires `sudo`.
