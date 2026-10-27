## Overview

dotnix is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, dotfiles, shell configuration, launch agents, and selected tool settings as code, with a single username source in `flake.nix`.

The supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. The main entry points are the [quick-start instructions](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#-quick-start) and the [daily commands](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#-commands).

## Quick Reference

The usual lifecycle is:

```sh
just switch       # apply the current platform configuration
just build        # build without activating
just generations  # list Home Manager generations
just show         # inspect flake outputs
just update       # update inputs
just test         # run the Python test suite
```

For a new Mac, run the [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) from the README. Use `just nix-proxy` only when the macOS Nix daemon needs its uncached downloads routed through Clash; it requires sudo.
