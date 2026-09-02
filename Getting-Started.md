## First Setup

On a new Mac, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Nix with the Determinate installer when necessary, detects `arm64` or `x86_64`, reads the flake username, and applies the matching Darwin target. If Nix was just installed, open a new terminal and run the command again so `nix` is on `PATH`.

With Nix already installed:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin
```

After `just` is available, `just switch` is the normal update command. Move an existing handwritten `~/.zshrc` aside before the first switch because Home Manager manages it.

## Bootstrap Notes

The macOS script configures binary-cache mirrors in `/etc/nix/nix.custom.conf`, keeps `cache.nixos.org` as fallback, adds the current user as trusted when needed, and restarts the daemon after a change. It is idempotent and refuses non-macOS systems or unsupported architectures. See [`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh).
