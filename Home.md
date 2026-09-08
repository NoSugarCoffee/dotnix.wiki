dotnix is a pinned Nix flake that applies a reproducible Home Manager environment to Linux and macOS. It installs command-line tools, desktop applications, shell configuration, agent tooling, and selected dotfiles from one version-controlled configuration.

## Overview

The flake tracks nixpkgs and Home Manager release 26.05, with an unstable nixpkgs input for selected newer packages. The public entry points are the [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix), and [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).

Supported outputs cover `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The same username value drives Home Manager attributes, home paths, CI, and bootstrap selection.

See [[Getting Started]] for installation and [[Operations]] for the regular apply/build workflow.

## Quick Reference

```sh
# First switch with an existing Nix installation
nix run .#home-manager -- switch --flake .#liangliangdai

# macOS-specific first switch
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Normal operation
just switch
just build
just generations
just update
just show
```

The no-Nix macOS bootstrap command is documented in [[Getting Started#Bootstrap-Notes]]. Package and activation behavior is defined in [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
