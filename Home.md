## Overview

dotnix is a reproducible Home Manager configuration for a personal Linux or macOS desktop. It keeps packages, dotfiles, and tool settings in a flake and applies the matching user/platform target with one command.

Supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. The configuration combines stable nixpkgs/Home Manager 26.05 with selected unstable packages, local packages, agent tooling, terminals, runtimes, and macOS applications.

See [[Getting Started]] for installation and [[Operations]] for routine commands.

## Quick Reference

- New macOS machine: curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
- Existing Nix installation: nix run .#home-manager -- switch --flake .#liangliangdai on Linux, or use the architecture-specific macOS target.
- Daily application: just switch
- Build without activation: just build
- Inspect outputs: just show

Source: [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md), [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).
