## Overview

dotnix is a reproducible Home Manager flake for Linux and macOS. It keeps packages, shell setup, application configuration, launch agents, and selected activation logic in version control, with targets for x86_64-linux, Apple Silicon macOS, and Intel macOS.

The supported baseline is nixpkgs and Home Manager 26.05. A normal update is applied with `just switch`; a new Mac can use the remote bootstrap script.

## Quick Start

For a new Mac, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

For an existing Nix installation, select the target matching the machine and run Home Manager, or use `just switch` from a checkout. The account name is centralized in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current platform configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Inspect flake outputs |
| `just update` | Update locked flake inputs |
| `just test` | Run the Python test suite |
| `just nix-proxy` | Configure the macOS Nix daemon proxy; requires `sudo` |

See [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md), [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile), and [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) for the command and activation details.
