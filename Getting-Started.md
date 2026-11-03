## Installation

### New macOS machine

With no local clone or Git installation, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Determinate Nix when necessary, downloads a source tarball, injects the current account, configures caches and proxy handling, and applies the matching Darwin Home Manager configuration. If Nix was just installed, open a new terminal and run the command again.

### Existing Nix installation

After forking, set the `username` in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), or evaluate the exported username. Then run the matching target:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After activation, use `just switch` for routine changes. On macOS, activation requires App Management permission for the terminal running Home Manager.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) accepts only macOS arm64 or Intel architectures, derives the target from `$USER` and `uname`, and uses a throwaway tarball checkout. It requires Determinate Nix so it can manage `/etc/nix/nix.custom.conf`.

The script adds Nix and NUR caches, trusted-user configuration, and proxy settings. Without a listening Clash proxy it can install and open Clash Verge first, then stop for a subscription; `DOTNIX_DIRECT=1` skips proxy routing and sends uncached downloads directly. Existing proxy configuration is checked so a rerun either starts the installed app or explains how to recover.
