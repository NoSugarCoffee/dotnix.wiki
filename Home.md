dotnix is a reproducible Home Manager flake for a personal desktop environment on Linux and macOS. It declares packages, shell configuration, application settings, and platform-specific integrations in one repository.

## Quick Reference

The supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. The username is declared once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and feeds the Home Manager target, home directory, bootstrap script, and CI.

For a new Mac, run the [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh). With Nix already installed, run:

```sh
nix run .#home-manager -- switch --flake .#liangliangdai       # Linux
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin
just switch
```

See [[Getting Started]] for installation and [[Operations]] for the regular workflow. The managed package set includes development runtimes, terminal tools, desktop applications, and coding-agent tools including pi.

## Project Links

- [README](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md)
- [Home Manager module](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix)
- [Package overlay](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix)
