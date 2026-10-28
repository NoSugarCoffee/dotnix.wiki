## Installation

### New macOS machine

Run the bootstrap script from a terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script selects `aarch64-darwin` or `x86_64-darwin` from `uname -m`, installs Determinate Nix when needed, downloads a temporary source tree, injects the current account, and applies Home Manager. If Nix was just installed, open a new terminal and run the command again.

### Existing Nix installation

Use the target matching the host architecture and account reported by `nix eval`:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After the first activation, `just switch` is the usual entry point. Move an existing `~/.zshrc` aside before activation; local shell additions belong in an untracked `~/.zshrc-local`.

## Bootstrap Notes

[`bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only and uses no clone or git checkout. It configures China mirrors, the NUR cache, trusted-user settings, and the Nix daemon proxy when required. It can install Clash Verge first when uncached downloads need a proxy but no proxy is listening.

Use `DOTNIX_DIRECT=1` when downloads should go directly or a TUN/system VPN already supplies routing. When a configured proxy is unavailable, bootstrap opens an existing Clash Verge app or reports the exact re-run command instead of proceeding with a broken daemon route.
