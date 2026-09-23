dotnix is a reproducible Home Manager configuration for Linux and macOS. It manages packages, shell behavior, application configuration, and desktop integrations from a single flake.

## Quick Reference

New Mac bootstrap:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

With Nix already installed:

```sh
nix run .#home-manager -- switch --flake .#liangliangdai
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin
```

Once `just` is available, `just switch` selects the current user and platform. See [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) and [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md) for commands, packages, and machine-behavior notes.

Other recipes are `just build`, `just generations`, `just show`, and `just update`. Git identity and other authentication-sensitive files remain machine-local; see [[Operations]].
