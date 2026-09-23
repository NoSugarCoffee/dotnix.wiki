## Prerequisites

Use Linux or macOS with Nix. The macOS bootstrap can install Determinate Nix automatically. A first activation downloads packages and requires network access.

## Installation

For a new Mac, run the bootstrap command from [[Home]]. It verifies macOS, detects Apple Silicon or Intel, evaluates the flake username, and selects the matching Darwin target.

For an existing Nix installation:

```sh
nix run .#home-manager -- switch --flake .#liangliangdai
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After activation, `just switch` is the normal update command. Move an existing hand-written `~/.zshrc` aside before the first switch because Home Manager manages zsh.

## Bootstrap Notes

The [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only. It rejects non-Darwin systems and unsupported architectures, installs Nix when `nix` is absent, and asks for a new terminal before rerunning after installation.

When Nix is present, it configures SJTU, TUNA, and USTC binary-cache mirrors in `/etc/nix/nix.custom.conf`, adds the invoking user to `extra-trusted-users`, restarts the daemon when settings change, and runs the architecture-specific Home Manager target. These settings are idempotent.
