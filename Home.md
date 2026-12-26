`dotnix` is a Home Manager flake for a reproducible desktop environment on Linux and macOS. It declares packages, shell setup, application configuration, launch agents, and activation behavior in version-controlled Nix modules.

## Supported platforms

The flake exposes `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin` configurations. Package availability is filtered per system; for example, Intel macOS omits packages that upstream does not build there.

## Setup and daily use

New macOS machines can bootstrap with the [bootstrap guide](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh). Existing installations use the platform-specific `nix run .#home-manager -- switch --flake` commands documented in the [README](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).

## Quick Reference

| Command | Purpose |
| --- | --- |
| `just switch` | Apply the Home Manager configuration and retain rollback generations. |
| `just build` | Evaluate and build without activating. |
| `just generations` | Inspect Home Manager generations. |
| `just update` | Update flake inputs. |
| `just test` | Run the Python and CI helper tests. |
| `just lint` | Run Nix, Python, and shell linters. |

The command recipes live in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile); automatic app placement and activation are defined in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
