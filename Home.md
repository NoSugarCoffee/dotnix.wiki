## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a declarative Home Manager flake for reproducible Linux and macOS workstations. It manages packages, shell configuration, desktop applications, launch agents, and selected tool settings from one repository. The flake targets NixOS-style Linux environments, Apple Silicon macOS, and Intel macOS, with packages omitted automatically when an upstream source does not support a platform.

The primary workflow is to bootstrap or install Nix, then apply the matching Home Manager configuration with `just switch`. The [Getting Started](https://github.com/NoSugarCoffee/dotnix/wiki/Getting-Started) page covers installation; [Operations](https://github.com/NoSugarCoffee/dotnix/wiki/Operations) covers routine changes and rollback-related commands.

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current configuration |
| `just build` | Build without activating |
| `just generations` | List Home Manager generations |
| `just update` | Update flake inputs |
| `just show` | Inspect flake outputs |
| `just test` | Run the repository's Python and shell integration tests |

The command definitions live in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). The account name is exposed as the `username` flake output and is consumed by bootstrap and CI; its default value is declared in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

Each successful switch retains the current and previous Home Manager generations, while the user profile retains its pre-switch version. `just generations` shows the available rollback points.
