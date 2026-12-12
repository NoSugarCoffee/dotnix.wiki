## Overview

dotnix is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, shell configuration, application settings, services, and activation tasks in one version-controlled configuration. The flake targets `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`, with package availability filtered by platform.

The quickest macOS path is the remote [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh). Existing Nix installations can use the platform-specific Home Manager commands in [[Getting Started]]. Routine changes use the recipes in [[Operations]].

## Quick Reference

| Task | Command |
|---|---|
| Apply the current platform configuration | `just switch` |
| Build without activating | `just build` |
| Show generations | `just generations` |
| Run tests | `just test` |
| Update flake inputs | `just update` |
| Inspect outputs | `just show` |
| Configure the macOS daemon proxy | `just nix-proxy` |

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the target from `$USER`, CPU architecture, and operating system. The [flake](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes the username and Home Manager configurations used by those recipes.
