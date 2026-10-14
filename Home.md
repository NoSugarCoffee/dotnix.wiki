dotnix is a reproducible Home Manager configuration for Linux and macOS. It keeps packages, application modules, shell configuration, and selected tool settings in one flake.

New macOS machines can bootstrap directly with the [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh); existing installations can use [[Getting Started]]. Package categories and platform scope are summarized in [[Packages]].

## Quick Reference

```sh
just switch       # apply the current Home Manager configuration
just build        # build the activation package without switching
just generations  # list Home Manager generations
just show         # inspect flake outputs
just update       # update flake inputs
```

See [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) for the recipes and [[Operations]] for workflow details. The main configuration entry points are [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), and the automatically imported [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) modules.
