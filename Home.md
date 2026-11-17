## Overview

dotnix is a reproducible Home Manager flake for a personal Linux and macOS desktop. It declares packages, dotfiles, shell configuration, application settings, launch agents, and activation tasks as code. The supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin.

The account name is centralized in `flake.nix`; on a new Mac, the bootstrap script injects the current account into a temporary source copy before the first switch. Daily changes are applied with `just switch`.

See [[Getting Started]] for installation, [[Packages]] for the managed software inventory, and [[Operations]] for routine commands.

## Quick Reference

| Command | Purpose |
|---|---|
| `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh \| bash` | Bootstrap a new Mac |
| `just switch` | Apply the current platform configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just update` | Update flake inputs |
| `just test` | Run the Python test suite |

Source: [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md), [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).
