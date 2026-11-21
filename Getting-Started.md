## Install and First Switch

### New macOS machine

The bootstrap script requires macOS and a supported Intel or Apple Silicon architecture. Run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

It installs Determinate Nix when necessary, downloads a temporary source tree, injects the current account, configures caches, and applies the matching Darwin Home Manager configuration. If Nix was newly installed, open a new terminal and run the command again.

If no Clash Verge proxy is available, the script installs and opens Clash Verge first, then stops so a subscription and node can be selected. Use `DOTNIX_DIRECT=1` to skip proxy routing. The proxy port must match [lib/proxy.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix).

### Existing Nix installation

From a checkout, select the target explicitly:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After `just` is available, use `just switch` for normal updates.

## Bootstrap Notes

[scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) rejects non-macOS systems and unsupported architectures. It requires the Determinate daemon on an existing macOS Nix install, configures binary-cache mirrors and trusted-user access, checks the Clash state, then runs Home Manager against a temporary tarball. The temporary source is removed on exit; no clone or local `git` checkout is required.
