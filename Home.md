## Overview

[dotnix](https://github.com/NoSugarCoffee/dotnix) is a reproducible Home Manager flake for Linux and macOS. It declares packages, shell configuration, agent settings, desktop applications, launch services, and activation-time setup in one version-controlled home environment.

The supported targets are x86_64 Linux, Apple Silicon macOS, and Intel macOS. The account name is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); the macOS bootstrap can inject the current account into a temporary source copy.

Use [[Getting Started]] for installation and [[Operations]] for routine switches, builds, and updates.

## Capabilities

App modules under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) install terminal tools, development runtimes, AI agents, and desktop applications. Home Manager also manages zsh, proxy variables, Nix caches, macOS app placement, LaunchAgents, and writable Codex/Claude/Pi settings.

#### Quick Reference

- New macOS machine: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash`
- Existing Nix installation: `nix run .#home-manager -- switch --flake .#$(nix eval --raw .#username)-<system>`
- Apply normally: `just switch`
- Build without activation: `just build`
- Inspect generations: `just generations`
- Run tests: `just test`

See [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md) for the managed-package table and machine-local caveats.
