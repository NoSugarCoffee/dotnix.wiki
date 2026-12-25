## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a reproducible Home Manager flake for Linux and macOS. It declares packages, dotfiles, shell behavior, agent settings, and platform services, targeting nixpkgs and Home Manager 26.05.

Supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. App modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) are imported automatically by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

The normal entry point is `just switch`; a new Apple machine can use the remote [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh).

## Quick Reference

| Task | Command |
|---|---|
| Apply configuration | `just switch` |
| Build without activation | `just build` |
| Show generations | `just generations` |
| Update flake inputs | `just update` |
| Inspect outputs | `just show` |
| Run tests | `just test` |
| Run linters | `just lint` |

The recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). Existing-Nix first switches and platform notes are in [`README.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).
