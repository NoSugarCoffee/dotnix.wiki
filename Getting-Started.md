## Prerequisites

Use a supported Linux or macOS system and a working Nix installation. Home Manager is supplied by the flake. On macOS, the bootstrap path installs Determinate Nix when needed.

## Installation

For a new macOS machine:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was installed, open a new terminal and run it again. With existing Nix, use the matching target:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

Move aside a hand-written `~/.zshrc` before the first macOS switch; keep machine-only settings in `~/.zshrc-local`.

## Bootstrap Notes

The [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) rejects non-macOS systems, maps `arm64` or `x86_64` to a Darwin target, reads the username from the remote flake, configures cache mirrors and trusted-user settings, and invokes Home Manager. System changes require interactive sudo access.
