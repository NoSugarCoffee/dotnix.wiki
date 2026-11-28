## Overview

dotnix is a reproducible Home Manager flake for a personal Linux and macOS environment. It declares packages, shell setup, application configuration, launch agents, and activation behavior in version-controlled Nix modules.

Supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The account name is defined once in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and can be rewritten for a new Mac by the bootstrap script.

The managed environment includes development tools, terminal applications, AI agents, browsers, networking tools, and platform-specific desktop applications. Settings that applications must keep writable are seeded and selectively managed rather than replaced by immutable links.

## Quick Start

For a new Mac without Nix:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

After Nix and Home Manager are available, apply the platform-specific configuration with `just switch`. See [[Getting Started]] for prerequisites and bootstrap behavior.

## Quick Reference

| Task | Command |
|---|---|
| Apply configuration | `just switch` |
| Build without activation | `just build` |
| List generations | `just generations` |
| Update inputs | `just update` |
| Inspect outputs | `just show` |
| Run tests | `just test` |
| Configure the macOS daemon proxy | `just nix-proxy` |

The recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). Use `scripts/refresh-macos-apps.sh` to refresh macOS Launch Services registrations without switching.
