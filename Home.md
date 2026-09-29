dotnix is a reproducible Home Manager configuration for the `liangliangdai` environment on Linux and macOS. It declares packages, shell behavior, application configuration, launch agents, proxy settings, and Nix maintenance in one flake.

The supported systems are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The flake follows nixpkgs and Home Manager 26.05, with selected packages from nixpkgs-unstable and local overlays for software not available in nixpkgs.

See [[Getting Started]] for installation and [[Operations]] for routine commands. The package inventory is in [[Packages]].

## Quick Reference

| Command | Purpose |
| --- | --- |
| `just switch` | Build and activate the Home Manager configuration. |
| `just build` | Build without activating. |
| `just generations` | List Home Manager generations. |
| `just show` | Inspect flake outputs. |
| `just update` | Update flake inputs. |

For a machine without Nix, run the [macOS bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh). The main declarations are in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
