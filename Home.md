dotnix is a reproducible Home Manager configuration for a personal Linux and macOS workstation. It pins nixpkgs and Home Manager 26.05, exposes platform-specific configurations, and installs packages, shell behavior, application settings, and local tools from one flake.

## Quick Reference

Bootstrap a new Mac without a local clone:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

For an existing Nix installation, run the matching first switch:

```sh
nix run .#home-manager -- switch --flake .#liangliangdai
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin
```

After installation, `just switch` applies the current platform configuration. The [README quick start](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#-quick-start) and [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) provide the operational commands.

The flake also exposes `build`, `generations`, `show`, and `update` recipes. The [managed package list](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#-managed-packages) is grouped by function and platform.
