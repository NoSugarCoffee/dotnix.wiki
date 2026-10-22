## Overview

dotnix is a reproducible Home Manager flake for Linux and macOS. It declares packages, shell configuration, application settings, launch agents, and activation behavior in version-controlled Nix modules, pinned to nixpkgs and Home Manager 26.05.

Targets are x86_64 Linux, Apple Silicon macOS, and Intel macOS. New macOS machines can use [`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh); existing Nix installations can follow [[Getting Started]]. Every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is imported automatically.

## Quick Reference

| Task | Command |
|---|---|
| First macOS setup | `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh \| bash` |
| Apply configuration | `just switch` |
| Build without switching | `just build` |
| List generations | `just generations` |
| Update inputs | `just update` |
| Show outputs | `just show` |
| Run tests | `just test` |
| Configure macOS daemon proxy | `just nix-proxy` |

See [[Packages]] for the managed inventory and [[Operations]] for routine workflows. Proxy values are in [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix).
