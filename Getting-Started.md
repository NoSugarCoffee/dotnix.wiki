## Installation and first switch

### New macOS machine

Run the remote bootstrap:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script validates the architecture, installs Determinate Nix if needed, downloads a source tarball, injects `$USER` into a temporary copy, configures mirrors and proxy handling, and switches the matching Darwin target. If Nix was just installed, open a new terminal and run it again.

The default proxy is `(127.0.0.1/redacted) If Clash is unavailable, set `DOTNIX_DIRECT=1`; if the proxy gate stops after installing Clash Verge, import a subscription and rerun. The full direct-mode command is documented in the [README](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#-quick-start).

### Existing Nix installation

From a checkout, run the target-specific Home Manager app:

```sh
# Linux
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"

# Apple Silicon Mac
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"

# Intel Mac
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After `just` is available, `just switch` is the normal command.

## Bootstrap Notes

[`bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only and does not require a local clone or Git. It downloads the repository tarball, rewrites the username and home-directory lines in a temporary checkout, and selects `aarch64-darwin` or `x86_64-darwin` from `uname -m`.

It clears shell proxy variables in direct mode, sets China mirrors, and configures the Nix daemon’s `impure-env` for the configured Clash proxy when needed. A missing or unavailable proxy causes a controlled stop after the initial Clash installation so uncached downloads do not fail unexpectedly.
