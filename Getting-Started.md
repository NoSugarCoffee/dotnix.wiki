## Prerequisites

- macOS for the one-line bootstrap; the script rejects other operating systems.
- A supported Apple Silicon or Intel Mac.
- A Determinate Nix installation for the full macOS bootstrap path.
- A working proxy at `127.0.0.1:7890` when uncached downloads must use Clash Verge, unless direct mode is selected.

## New macOS Machine

Run the bootstrap without cloning the repository:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix is newly installed, open a new terminal and run the command again. If Clash Verge is not already available, bootstrap installs and opens it first; import a subscription, select a node, verify the mixed port, and re-run. To bypass proxy routing, clear inherited proxy variables and set `DOTNIX_DIRECT=1` as shown in the README.

## Existing Nix Installation

Run the matching Home Manager target from a checkout:

```sh
# Linux
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"

# Apple Silicon macOS
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"

# Intel macOS
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After activation, use `just switch` for normal updates. Move an existing `~/.zshrc` aside before the first switch; local shell additions belong in an untracked `~/.zshrc-local`.

## Bootstrap Notes

[`bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) validates Darwin and maps `arm64` to `aarch64-darwin` or `x86_64` to `x86_64-darwin`. It downloads a tarball, injects `$USER` and `$HOME` into a temporary copy, configures trusted users and binary caches, then applies `${USER}-${system}`.

It requires the Determinate daemon plist. It adds TUNA and USTC mirrors plus the NoSugarCoffee cache, and can configure daemon proxy routing through the helper in `scripts/nix-daemon-proxy.sh`. With no active proxy it can install Clash Verge alone and stop for configuration. `DOTNIX_DIRECT=1` removes proxy environment variables and skips the proxy gate.
