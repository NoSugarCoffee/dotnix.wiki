dotnix is a reproducible Home Manager flake for a personal Linux and macOS workstation. It declares packages, shell configuration, desktop applications, launch agents, and selected tool settings in one repository.

## Supported environments

The flake targets `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The account name is defined once in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); bootstrap and local development copies rewrite that account for the current machine.

## Quick Reference

Use the one-line macOS bootstrap when Nix is absent:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

For an existing checkout, `just switch` applies the current platform configuration. Other useful recipes are `just build`, `just generations`, `just show`, and `just update`; see [[Operations]].

The managed inventory spans AI tools, terminals, editors, development utilities, browsers, screen recording, networking, and desktop utilities. macOS application bundles are copied out of the Nix store by the activation logic in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix); bundles with system extensions are routed to `/Applications`.

- First macOS setup: the bootstrap command above.
- Existing Nix setup: `nix run .#home-manager -- switch --flake .#<user>-<system>`.
- Daily application: `just switch`.
- Machine-local shell additions: `~/.zshrc-local`.
- Machine-local Git identity: a hand-written `~/.gitconfig`.
- Android SDK path: `$ANDROID_HOME`, linked to the Home Manager package path.

Source: [`README.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md), [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile), and [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
