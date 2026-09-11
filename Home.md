## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a reproducible [Home Manager](https://github.com/nix-community/home-manager) configuration for Linux and macOS. Packages, shell configuration, tool settings, and platform-specific applications are declared in Nix and applied with one platform-aware command. The flake pins the 26.05 nixpkgs and Home Manager release lines while selectively using nixpkgs-unstable for newer packages.

Supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. The configured username is `liangliangdai`; forks change it in one place in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

See [[Getting Started]] for installation and [[Operations]] for the regular workflow.

## Capabilities

The home environment includes coding-agent tooling, terminals, shells, editors, version-control clients, runtimes, browsers, clipboard utilities, screen recording, networking, and macOS GUI applications. Local packages fill gaps in nixpkgs, including PI-Desktop, Pi, ccstatusline, agent-access, and several repacked macOS applications.

## Reproducibility boundaries

Nix manages the declared package set and generated configuration. Git identity, selected Claude settings, machine-local shell additions, and project-specific runtime pins remain user-owned where portability or secrets make that boundary useful. See [[Operations|Operations#Configuration-Boundaries]].

## Quick Reference

| Task | Command |
|---|---|
| Apply the current target | `just switch` |
| Build without activating | `just build` |
| List generations | `just generations` |
| Inspect outputs | `just show` |
| Update inputs | `just update` |

The recipes are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). A new macOS machine can start with the [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh).
