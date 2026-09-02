## Prerequisites

A supported machine needs Nix and a checkout of this repository. On macOS, the bootstrap script can install Determinate Nix before applying the configuration.

## Installation

For a new Mac, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was just installed, open a new terminal and run the command again. The script selects `aarch64-darwin` or `x86_64-darwin) from the host architecture and evaluates the flake username before switching.

With Nix already installed, invoke Home Manager directly:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin
```

After the first successful switch, use `just switch` for routine application. See [[Operations]] for the available commands.

## Bootstrap Notes

The [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only and exits on other systems. It configures mainland-China binary-cache mirrors in `/etc/nix/nix.custom.conf), ensures the invoking user is trusted, restarts the Nix daemon when those settings change, and preserves `cache.nixos.org` as a fallback. These system-level steps require interactive sudo access.
