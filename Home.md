This repository is a reproducible Home Manager configuration for a personal development environment on Linux and macOS. The flake pins nixpkgs and Home Manager, installs CLI and desktop tools, manages shell and editor configuration, and builds local packages for software unavailable in nixpkgs.

The main entry points are [[Getting Started|Getting-Started]] for installation, [[Operations]] for daily commands, and [[Packages]] for the managed environment.

## Quick Reference

Run these from a checkout with Nix available:

```sh
just switch       # apply the current platform configuration
just build        # build without activating
just generations  # list Home Manager generations
just show         # inspect flake outputs
just update       # update flake.lock
```

The command definitions live in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). Platform-specific configuration and package selection are in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
