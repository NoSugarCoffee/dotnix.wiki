This repository is a declarative Home Manager flake for a personal desktop environment on Linux and macOS. It manages packages, shell configuration, tool settings, launch agents, and local package overlays from one version-controlled configuration.

## Quick Reference

The flake pins nixpkgs and Home Manager to the 26.05 release line, while selectively using nixpkgs-unstable for newer packages. Supported targets include x86_64 Linux, Apple Silicon macOS, and Intel macOS.

Routine commands are provided by [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile):

| Command | Purpose |
| --- | --- |
| `just switch` | Apply the Home Manager activation |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just update` | Update flake inputs |
| `just show` | Display flake outputs |

The username is declared once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) as `username`; configuration attribute names, home paths, CI, and bootstrap targets derive from it. See [[Getting Started]] and [[Operations]] for workflows.
