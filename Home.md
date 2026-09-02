dotnix is a declarative Home Manager configuration for a reproducible desktop environment on Linux and macOS. The flake manages packages, shell behavior, tool configuration, launch agents, and selected local utilities from one version-controlled repository.

The configuration supports x86_64 Linux, Apple Silicon macOS, and Intel macOS. A new Mac can bootstrap directly from GitHub; machines with Nix can invoke the exposed Home Manager app or use the repository’s [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).

See [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md) for the complete managed-package list and rationale.

## Quick Reference

| Command | Purpose |
| --- | --- |
| `just switch` | Build and apply the current platform’s Home Manager configuration |
| `just build` | Build the activation package without applying it |
| `just generations` | List Home Manager generations |
| `just update` | Update flake inputs |
| `just show` | Inspect the flake outputs |

The configuration’s username is declared once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); platform-specific target names and home directories derive from it.
