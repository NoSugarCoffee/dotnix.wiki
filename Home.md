## Overview

dotnix is a reproducible Home Manager flake for Linux and macOS. It declares packages, dotfiles, shell configuration, application settings, launch agents, and activation behavior in version-controlled Nix modules. The supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

A new macOS machine can bootstrap directly with the [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh). Existing installations use the [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) for switching, building, inspection, testing, and input updates.

## Quick Reference

| Task | Command |
|---|---|
| Apply the current configuration | `just switch` |
| Build without activating | `just build` |
| Show generations | `just generations` |
| Inspect flake outputs | `just show` |
| Update locked inputs | `just update` |
| Run tests | `just test` |
| Configure the macOS Nix daemon proxy | `just nix-proxy` |

The first switch may require macOS permissions for application management. Machine-local shell and identity settings remain outside the declarative files; see [[Operations]] and [[Operations|Operations#Configuration-Boundaries]].
