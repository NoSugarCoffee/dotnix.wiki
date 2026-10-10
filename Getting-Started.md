## Prerequisites

A macOS bootstrap requires a supported Apple Silicon or Intel Mac and a terminal that can run the Determinate Nix installer. Existing Linux and macOS installations need Nix with flakes enabled. Home Manager is supplied by the flake, so it need not be installed separately.

## New macOS Machine

Run the bootstrap script:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

## Bootstrap Notes

The script in [scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) verifies Darwin and the CPU architecture, evaluates the username from the flake, installs Nix when absent, and applies the matching Darwin Home Manager target. If Nix was just installed, open a new terminal and run the command again.

The bootstrap also configures mainland-China binary-cache mirrors and trusted-user settings in Determinate Nix's /etc/nix/nix.custom.conf, restarting the daemon when those settings change.

## Existing Nix Installation

From a checkout, run the target for the current machine:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After the first activation, use just switch from the repository. Move an existing ~/.zshrc aside before switching; machine-local shell additions belong in an untracked ~/.zshrc-local.
