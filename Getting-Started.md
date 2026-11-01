## Installation

For a new macOS machine, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Determinate Nix when needed, then applies the configuration for the current architecture. If Nix was just installed, open a new terminal and run the command again. If a proxy is not available, use `DOTNIX_DIRECT=1` with shell proxy variables unset, or start Clash Verge and rerun.

With an existing Nix installation, run the matching command:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

On the first switch, move an existing `~/.zshrc` aside; machine-local shell settings belong in the untracked `~/.zshrc-local`.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) accepts only Darwin, maps `arm64` to `aarch64-darwin` and `x86_64` to `x86_64-darwin`, downloads the repository tarball without requiring Git, and rewrites the account and home-directory lines in a temporary copy.

It configures cache mirrors and the NoSugarCoffee cache, ensures the account is trusted by the daemon, and coordinates the Clash proxy. When the proxy is unavailable it can install/open Clash first and stop so the user can select a node before retrying. `DOTNIX_DIRECT=1` skips proxy routing and allows uncached downloads to go directly.
