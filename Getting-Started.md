## Installation

For a new macOS machine, run the remote bootstrap:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Determinate Nix when needed, injects the current account into a temporary source copy, configures caches and proxy behavior, and switches the matching Darwin target. If Nix was newly installed, open a new terminal and rerun it. Use `DOTNIX_DIRECT=1` when direct downloads are intended.

With an existing Nix installation, run the target-specific first switch from a checkout:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After installation, `just switch` is the normal update command.

## Bootstrap Notes

`scripts/bootstrap-macos.sh` is macOS-only. It validates the architecture, downloads a source archive without requiring Git, rewrites the configured username and home directory in a throwaway copy, then invokes Home Manager for the matching Darwin output. The repository’s configured username remains unchanged.

When a proxy is configured, the bootstrap can open or use Clash Verge before uncached downloads. `DOTNIX_DIRECT=1` skips proxy routing and removes an existing dotnix daemon proxy setting when applicable. A machine needs appropriate Nix permissions and, for activation, macOS App Management permission.
