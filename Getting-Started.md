## Prerequisites

Use a supported Linux or macOS system and a checkout of this repository. The configuration targets the username declared in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). On macOS, move an existing hand-written `~/.zshrc` aside before the first switch because Home Manager manages it.

## Installation

On a new macOS machine, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If the Determinate installer was just installed, open a new terminal and run the command again. With Nix already installed, use the matching target:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After the first activation, install or expose `just` and use `just switch` for normal updates.

## Bootstrap Notes

The [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) accepts only Darwin arm64 or x86_64, installs Determinate Nix when `nix` is absent, and reads the username with `nix eval --raw .#username`. It writes optional SJTU, TUNA, and USTC substituters to `/etc/nix/nix.custom.conf`, ensures the user is trusted, restarts the daemon when needed, and invokes the matching Home Manager target. A nonzero switch exits with its failure status.
