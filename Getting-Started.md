## Installation

### New macOS machine

Run the bootstrap script from a terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Determinate Nix when needed, then asks for a new terminal and a rerun. It downloads a temporary source tree, injects the current `$USER` and `$HOME`, configures caches and proxy handling, and applies the matching Darwin Home Manager configuration.

If a shell has stale Clash proxy variables while the proxy is unavailable, use the direct recovery form:

```sh
env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY -u all_proxy -u ALL_PROXY DOTNIX_DIRECT=1 bash
```

For the piped command, apply the unset variables to both `curl` and `bash` as shown in the [README](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md). `DOTNIX_DIRECT=1` bypasses daemon proxy routing; otherwise the bootstrap may install and open Clash Verge first.

### Existing Nix installation

From a checkout with flakes enabled, run the configuration matching the host:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

Use only the command corresponding to the host. After `just` is available, `just switch` is the normal update path.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only and rejects unsupported architectures. It requires a Determinate Nix daemon, adds cache mirrors and the NoSugarCoffee cache idempotently, and ensures the current user is trusted by the daemon. When the configured proxy is unavailable, it can install Clash Verge alone, open it, and stop so a subscription and node can be selected before rerunning. Existing proxy configuration is detected and reported rather than silently fetching through a dead endpoint.
