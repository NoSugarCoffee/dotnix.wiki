## Overview

`dotnix` is a reproducible Home Manager flake for a personal Linux and macOS environment. It declares packages, shell setup, application configuration, launch agents, and selected tool settings in version-controlled Nix.

The flake follows nixpkgs and Home Manager 26.05, supports x86_64 Linux plus Apple Silicon and Intel macOS, and composes stable packages with selected unstable and external AI-agent inputs. See [[Getting Started]] for installation and [[Operations]] for the daily workflow.

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Apply the current platform configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Inspect flake outputs |
| `just update` | Update flake inputs |

The direct first-switch commands are documented in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md). The command recipes live in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).
