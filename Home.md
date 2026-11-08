## Overview

`dotnix` is a reproducible Home Manager flake for Linux and macOS. It declares packages, dotfiles, shell behavior, and developer-tool configuration as code, with targets for `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

The configuration includes terminal tools, editors, development runtimes, browsers, networking utilities, desktop applications, and AI-agent tools. App modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) are imported automatically by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

For installation, see [[Getting Started]]. For routine changes and checks, see [[Operations]].

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Apply the Home Manager configuration |
| `just build` | Build without activating |
| `just generations` | List Home Manager generations |
| `just update` | Update flake inputs |
| `just show` | Inspect flake outputs |
| `just test` | Run the Python test suite |
| `just nix-proxy` | Configure daemon downloads through Clash on macOS |

The commands are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). First-switch commands and bootstrap behavior are documented in [[Getting Started]].
