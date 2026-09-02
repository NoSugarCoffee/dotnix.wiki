## Prerequisites

The configuration requires Nix with flakes enabled. A local clone is needed for commands using `.`; the macOS bootstrap path fetches the flake directly from GitHub.

## New macOS Machine

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script accepts Apple Silicon and Intel Macs. If it installs Nix, open a new terminal and run the command again.

## Existing Nix Installation

From a checkout, select the matching target:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-linux

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After the first switch, use `just switch`. Move an existing hand-written `~/.zshrc` aside first because zsh is managed.

## Forking

Change `username` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), then update the git name and email in `home/home.nix`. Configuration names, home paths, CI values, and the bootstrap target derive from that username.

## Bootstrap Notes

[bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) checks OS and CPU, evaluates `.#username`, and runs the architecture-specific target. It can add SJTU, TUNA, and USTC binary-cache mirrors while retaining `cache.nixos.org` as fallback.
