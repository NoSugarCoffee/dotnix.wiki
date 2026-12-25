## Installation

### New macOS machine

The bootstrap installs Determinate Nix when needed, prepares caches and daemon settings, selects the current user’s Darwin target, and applies the configuration:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If the managed proxy is unavailable, use the documented direct form with `DOTNIX_DIRECT=1` in [`README.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md). Re-run after a newly installed Nix becomes available.

### Existing Nix installation

From a checkout, choose the target matching the host:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

The account name comes from `username` in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). On macOS, grant the requested application permissions after activation.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) validates Apple architecture, downloads the repository without requiring Git, and injects the invoking `$USER` into a temporary source copy. It configures the Determinate daemon, trusted users, binary caches, and proxy routing before switching the matching `aarch64-darwin` or `x86_64-darwin` configuration.

When no proxy is listening, it can install/open Clash Verge first and stop with instructions to start a node and rerun. `DOTNIX_DIRECT=1` bypasses that gate for direct downloads. The source checkout is temporary; changes are applied through Home Manager rather than committed back to the repository.
