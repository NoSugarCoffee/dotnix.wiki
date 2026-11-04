## Overview

dotnix is a Home Manager flake for a reproducible, declarative Linux and macOS home environment. It manages packages, application bundles, shell setup, and selected tool settings from one version-controlled configuration. The flake targets Linux, Apple Silicon macOS, and Intel macOS.

Use [[Getting Started]] for first setup, then [[Operations]] for routine switches and maintenance. The package inventory is summarized in [[Packages]].

## Quick Reference

| Command | Purpose |
|---|---|
| `just switch` | Apply the current platform's Home Manager configuration. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just update` | Update flake inputs. |
| `just test` | Run the Python test suite with CI-compatible tools. |

The command definitions live in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile), while the supported outputs are defined in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).
