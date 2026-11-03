## Overview

`dotnix` is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, dotfiles, and tool settings in one version-controlled configuration, targeting `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

The normal entry point is `just switch`; new Macs can use the remote [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh). The configuration supports terminal and development tools, AI agents, desktop applications, browser extensions, proxy-aware Nix downloads, and platform-specific services.

## Quick Reference

| Task | Command |
|---|---|
| Apply configuration | `just switch` |
| Build without activating | `just build` |
| Inspect outputs | `just show` |
| List generations | `just generations` |
| Update inputs | `just update` |
| Run tests | `just test` |
| Configure the macOS daemon proxy | `just nix-proxy` |

The recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). The shared activation and package wiring live in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
