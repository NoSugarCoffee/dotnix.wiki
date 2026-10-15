## Prerequisites

A supported machine needs Nix with flakes and `nix-command` enabled. The repository supplies Home Manager through the flake, so a separate global Home Manager installation is not required. On macOS, the bootstrap path assumes a Determinate Nix daemon and an account able to update its system configuration.

## New macOS machine

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script verifies macOS and the CPU architecture, installs Determinate Nix if `nix` is missing, and asks for a new terminal after that installation. Re-running downloads the repository tarball, injects `$USER` and `$HOME` into a temporary copy, configures binary-cache mirrors and the trusted user, checks the daemon, and runs the matching Home Manager configuration.

Open the Tailscale app after switching and approve its VPN/system extension prompts. Move an existing `~/.zshrc` aside before the first switch; local shell additions belong in `~/.zshrc-local`.

## Existing Nix installation

```sh
# Linux
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"

# Apple Silicon macOS
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"

# Intel macOS
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After the first successful setup, `just switch` is the normal entry point. `just build` evaluates the activation package without applying it.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only and supports `arm64` and `x86_64`. It refuses an existing non-Determinate Nix installation and reports an unreachable daemon instead of attempting a switch. It uses a throwaway tarball copy, so no clone or Git CLI is needed and the repository checkout is not modified.

The script appends China cache mirrors to `/etc/nix/nix.custom.conf`, adds the current user to `extra-trusted-users`, restarts the daemon when those values change, and then invokes Home Manager. These steps require the user’s `sudo` authorization.
