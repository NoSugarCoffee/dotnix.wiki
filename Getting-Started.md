## Prerequisites

Use Nix with flakes enabled. The repository targets Home Manager 26.05 and supports x86_64 Linux plus Intel and Apple Silicon macOS.

## Installation

For a new Mac, run:

    curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash

The script installs Determinate Nix when necessary and then applies the architecture-specific remote flake target. If Nix was just installed, open a new terminal and run the command again.

With Nix already installed, clone the repository and run the matching target:

    # Linux
    nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-linux

    # Apple Silicon Mac
    nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

    # Intel Mac
    nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin

After just is available, use just switch for later activations. On macOS, move an existing hand-written ~/.zshrc aside before the first switch.

## Bootstrap Notes

The macOS bootstrap validates Darwin and the CPU architecture, reads the username from the remote flake with nix eval, and constructs the target name. It configures optional China mainland binary-cache mirrors in Determinate Nix’s /etc/nix/nix.custom.conf, adds the invoking user as trusted, restarts the daemon when that file changes, and runs Home Manager.

The script is idempotent for mirror and trusted-user entries. The first run that installs Nix exits after printing a re-run command so the new PATH is available.

Source: [scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh).
