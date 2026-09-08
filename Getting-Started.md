## Prerequisites

An existing installation needs Nix with flakes enabled and a checkout of this repository. The first Home Manager switch can run through the flake's `home-manager` app; `just` is installed by the resulting profile.

For a new Apple machine, use the bootstrap command below. On Linux, or when Nix is already installed, use the direct switch commands.

## Installation

New macOS machine without Nix:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If the Determinate installer was just installed, open a new terminal and run the command again. With Nix already available:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

Move an existing hand-written `~/.zshrc` aside before the first switch; Home Manager will not overwrite it. Put machine-only shell settings in `~/.zshrc-local`.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is intended for macOS. It determines the architecture, installs Nix with the Determinate installer when `nix` is unavailable, reads the repository username with `nix eval --raw .#username`, configures mainland-China substituters, and runs the matching Home Manager app. It uses the current checkout or a temporary flake reference according to the bootstrap path.

The script restarts the Nix daemon after writing `/etc/nix/nix.custom.conf`; `cache.nixos.org` remains a fallback. Installation can require a new terminal so the freshly installed Nix environment is loaded.
