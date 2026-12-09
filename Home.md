## Overview

dotnix is a reproducible Home Manager flake for Linux and macOS. It declares packages, shell configuration, application settings, launch services, proxy behavior, and activation tasks in version-controlled Nix modules. The flake targets `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`, while filtering packages that are unavailable on a selected platform.

The [README quick start](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#-quick-start) covers new macOS bootstrap and first-switch commands. The [flake](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) selects the account and platform outputs; [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) assembles the Home Manager profile.

## User-facing capabilities

- Declarative command-line tools, development runtimes, terminals, browsers, and desktop applications through `apps/` modules.
- Automatic importing of app modules, shared shell paths and proxy variables, and platform-specific launch agents.
- Home Manager activation for macOS app placement, agent settings, Pi extensions, asdf runtimes, and scheduled Nix garbage collection.
- Appearance-aware terminal tooling: Kitty selects Catppuccin Latte or Mocha with the OS appearance, Zellij follows the same light/dark choice, and Claude Code uses its automatic theme.

## Quick Reference

| Task | Command | Source |
|---|---|---|
| Apply the profile | `just switch` | [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) |
| Build without switching | `just build` | [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) |
| Inspect generations | `just generations` | [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) |
| Inspect flake outputs | `just show` | [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) |
| Update inputs | `just update` | [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) |
| Run tests | `just test` | [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) |
| Configure the macOS Nix proxy | `just nix-proxy` | [`scripts/nix-daemon-proxy.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/nix-daemon-proxy.sh) |
| Refresh macOS app registrations | `bash scripts/refresh-macos-apps.sh` | [`scripts/refresh-macos-apps.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/refresh-macos-apps.sh) |

`just switch` resolves the current account and architecture through `scripts/local-flake.sh`; the explicit first-switch commands are documented in [[Getting Started]].
