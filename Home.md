## Overview

dotnix is a reproducible, declarative Home Manager configuration for Linux and macOS. It keeps packages, dotfiles, and tool settings in one flake, with platform-specific outputs for `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

The account name is defined once in `flake.nix`; the macOS bootstrap can inject the current account into a temporary source copy. The app modules under `apps/` are imported automatically by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

See [[Getting Started]] for installation and [[Operations]] for the daily workflow.

## Quick Reference

The usual command is:

```sh
just switch
```

Other useful recipes are `just build`, `just generations`, `just show`, `just update`, and `just test`. On macOS, `just nix-proxy` configures daemon downloads through the proxy in [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix) and requires `sudo`.

Source: [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile)
