## Overview

dotnix is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, application bundles, shell configuration, and tool settings as code, with targets for x86_64-linux, aarch64-darwin, and x86_64-darwin.

The configured account is defined once in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). The macOS bootstrap script can inject the current account into a temporary source tree, so a new machine does not require editing or cloning the repository.

## Capabilities

The modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) manage terminal tools, development runtimes, browsers, AI tools, desktop applications, and platform services. Home Manager also manages selected settings and activation steps, while machine-local identity and writable agent settings remain outside the declarative baseline.

See [[Getting Started]] for installation and [[Operations]] for routine commands.

## Quick Reference

- New macOS machine: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash`
- Existing installation: `nix run .#home-manager -- switch --flake .#$(nix eval --raw .#username)-<system>`
- Apply daily changes: `just switch`
- Build without activation: `just build`
- Inspect outputs: `just show`
- Update inputs: `just update`
- Run tests: `just test`

The corresponding recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).
