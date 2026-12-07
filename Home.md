## Overview

dotnix is a reproducible Home Manager flake for a personal Linux and macOS environment. It declares packages, dotfiles, and tool settings for x86_64 Linux, Apple Silicon macOS, and Intel macOS. The account name is centralized in `flake.nix`; the macOS bootstrap can rewrite it for a new machine.

Start with [[Getting Started]] and use [[Operations]] for routine switches, builds, and updates. The managed package inventory is summarized in [[Packages]].

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Apply the current platform configuration. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just update` | Update flake inputs. |
| `just test` | Run the Python test suite with CI-compatible tools. |

The command definitions are in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). The main Home Manager module is [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
