## Installation

### New macOS machine

The bootstrap script is macOS-only. It validates the CPU (`arm64` or `x86_64`), installs Determinate Nix when needed, downloads a temporary tarball, injects the current account, configures caches and trusted-user settings, and applies the matching Darwin Home Manager target:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was just installed, open a new terminal and run the command again. The first run may install Clash Verge separately and stop so a subscription and node can be selected. Use `DOTNIX_DIRECT=1` when downloads should bypass the proxy.

### Existing Nix installation

Run the target matching the host:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After `just` is available, normal changes use `just switch`.

## Bootstrap Notes

The script avoids a local clone and git: it downloads the selected branch as a tarball, rewrites the account in a temporary directory, then removes that directory on exit. It adds mainland China mirrors and the NUR cache to the Determinate daemon configuration, ensures the user is trusted, and optionally configures the Nix daemon to use `(127.0.0.1/redacted) proxy-dependent full switch waits for Clash Verge. `DOTNIX_DIRECT=1` clears proxy environment variables, removes proxy daemon routing when present, and continues with direct downloads. A nonstandard proxy port requires changing [lib/proxy.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix).
