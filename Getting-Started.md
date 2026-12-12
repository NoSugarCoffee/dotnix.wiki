## Installation

### New macOS machine

Run the remote bootstrap script:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Determinate Nix when necessary, then asks for a new terminal and a rerun. It selects `aarch64-darwin` or `x86_64-darwin` from `uname -m`, downloads a temporary source tree, injects the current account, and applies the matching Home Manager target.

### Existing Nix installation

From a checkout, run the target matching the host:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After activation, `just switch` is the normal update command. The account is declared once in `flake.nix`; forks change that value, while bootstrap rewrites it in a throwaway copy for a new machine.

## Bootstrap Notes

The macOS script requires Darwin and a supported architecture. It requires the Determinate daemon when Nix is already installed, configures China mirrors and the NoSugarCoffee cache, adds the current user as trusted, and coordinates the daemon proxy from `lib/proxy.nix`.

If no proxy is listening, it can install and open Clash Verge first, then stop for a subscription and node selection. Re-run after the proxy is ready. Set `DOTNIX_DIRECT=1` to clear proxy variables, skip proxy routing, and perform uncached downloads directly. If a proxy is configured but unavailable, the script reports how to start the existing Clash Verge or use the direct mode.
