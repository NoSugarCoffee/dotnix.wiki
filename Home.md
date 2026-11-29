## Overview

dotnix is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, dotfiles, shell configuration, agent settings, and platform services in one repository, with nixpkgs and Home Manager pinned to the 26.05 release.

The supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. Platform-specific modules select the appropriate package set and omit packages unavailable on a target.

Start with [[Getting Started]] and use [[Operations]] for routine switches, builds, and updates.

## Quick Reference

The most common commands are:

```sh
just switch       # apply the Home Manager generation
just build        # build without activating
just generations  # inspect generations
just update       # update flake inputs
just test         # run the test suite
```

The development shell supplies `just`; `just show` displays flake outputs. Source: [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).
