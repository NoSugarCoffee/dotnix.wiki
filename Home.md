## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a Home Manager flake for a reproducible Linux and macOS home environment. It declares packages, dotfiles, shell behavior, and application settings, then applies them with one platform-aware configuration.

The flake targets x86_64 Linux, Apple Silicon macOS, and Intel macOS. The account name is defined once in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); the macOS bootstrap script can inject the current account into a throwaway source copy.

Start with [[Getting Started]] and use [[Operations]] for routine changes. [[Packages]] summarizes the managed software and external package sets.

## Quick Reference

| Task | Command |
|---|---|
| Apply the current platform | `just switch` |
| Build without activating | `just build` |
| Inspect generations | `just generations` |
| Show flake outputs | `just show` |
| Update inputs | `just update` |
| Run tests | `just test` |

The recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). On a new Mac, use the bootstrap command in [[Getting Started]].
