## Overview

`dotnix` is a reproducible Home Manager flake for a personal Linux and macOS environment. It declares packages, shell configuration, application settings, launch agents, and activation tasks in version-controlled Nix.

The stable graph follows nixpkgs and Home Manager 26.05. The configuration supports x86_64 Linux, Apple Silicon macOS, and Intel macOS. A single username value in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) drives Home Manager attributes, home paths, CI, and bootstrap targets.

## Capabilities

- Installs CLI tools, desktop applications, AI agents, editors, browsers, and utilities through Home Manager.
- Uses platform filtering so unavailable packages are skipped on other systems.
- Provides managed shell, Kitty, Zellij, proxy, Nix, Colima, asdf, Codex, Claude Code, and Pi configuration.
- Copies macOS application bundles into a writable Home Manager directory and preserves privacy grants by re-signing ad-hoc-signed bundles when a login keychain is available.

See [[Getting Started]] for installation and [[Operations]] for the normal lifecycle.

## Quick Reference

Run these from the repository root:

```sh
just switch       # apply the current platform configuration
just build        # build the activation package without switching
just generations  # list Home Manager generations
just show         # inspect flake outputs
just update       # update locked inputs
```

For a first install, use `nix run .#home-manager -- switch --flake .#<username>-<system>` as described in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md). The `justfile` derives `USER`, architecture, operating system, and the matching configuration name automatically.

Relevant source: [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile), [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).
