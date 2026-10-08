## Prerequisites

A supported system is required: x86_64 Linux, Apple Silicon macOS, or Intel macOS. The flake supplies the `home-manager` app, so an existing Nix installation is sufficient for the first switch. macOS bootstrap also requires `curl` and permission to run the Determinate installer when Nix is absent.

## Existing Nix installation

Clone the repository, then run the target for the current platform:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After activation, use `just switch` for subsequent changes.

## New macOS machine

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

Move an existing `~/.zshrc` aside before the first switch; managed zsh sources optional machine-local settings from `~/.zshrc-local`. Git identity remains outside Home Manager.

## Forking

Change `username` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Home configuration names, home directories, CI values, and bootstrap target selection derive from that value.
