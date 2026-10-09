dotnix is a reproducible Home Manager flake for a personal Linux and macOS environment. It declares packages, shell configuration, application settings, activation steps, and platform-specific services in version-controlled Nix.

## Capabilities

The configuration targets x86_64 Linux, Apple Silicon macOS, and Intel macOS. It provides a shared CLI and development toolset, optional desktop applications, AI-agent tooling, declarative zsh and terminal configuration, and machine-aware launch agents.

The username is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and drives Home Manager target names, paths, CI, and bootstrap evaluation.

## Quick Links

- [[Getting Started]] — bootstrap a new macOS machine or perform the first switch.
- [[Operations]] — apply, build, inspect, and update the flake.
- [[Packages]] — understand the managed package set and local repacks.

## Quick Reference

```sh
just switch       # apply the current platform configuration
just build        # build the activation package without switching
just generations  # list Home Manager generations
just show         # inspect flake outputs
just update       # update locked inputs
```

The recipes are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).
