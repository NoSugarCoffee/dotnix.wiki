## Overview

dotnix is a personal [Home Manager](https://github.com/nix-community/home-manager) flake for reproducible desktop environments on Linux and macOS. Packages, shell behavior, application configuration, and selected activation steps are declared in version-controlled Nix.

The flake supports x86_64 Linux plus Apple Silicon and Intel macOS. A new Mac can bootstrap from GitHub with the supplied script; an existing Nix installation can invoke the Home Manager app directly. See [[Getting Started]] for installation and [[Operations]] for the daily workflow.

## Quick Reference

| Command | Purpose |
| --- | --- |
| `just switch` | Apply the current Home Manager configuration |
| `just build` | Build an activation package without switching |
| `just generations` | List Home Manager generations |
| `just update` | Update flake inputs |
| `just show` | Inspect flake outputs |

The project keeps the username in one flake variable, so a fork can rebrand its generated targets by changing that value and the Git identity in `home/home.nix`.
