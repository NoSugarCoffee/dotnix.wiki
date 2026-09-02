## New macOS machine

The [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) installs Determinate Nix when needed and applies the target matching the current Mac architecture:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was just installed, open a new terminal and run the command again so the new `nix` executable is on `PATH`.

## Existing Nix installation

From a clone of the repository, run the Home Manager app directly:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After `just` is available, `just switch` selects the current user and architecture automatically.

## Bootstrap Notes

The script is macOS-only. It detects `arm64` or `x86_64`, evaluates the flake’s exported username, and constructs the matching Home Manager target. It also adds mainland-China binary-cache mirrors and trusted-user configuration to Determinate Nix’s `/etc/nix/nix.custom.conf` when necessary, then restarts the daemon before switching.

The script is idempotent for those cache settings and leaves `cache.nixos.org` as a fallback. The switch fetches the flake directly from GitHub, so a local clone is not required.
