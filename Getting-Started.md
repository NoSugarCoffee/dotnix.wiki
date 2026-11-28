## Installation Paths

### New macOS machine

The bootstrap script supports Apple Silicon and Intel Macs. It verifies macOS, installs Determinate Nix when needed, downloads a temporary copy of the repository, rewrites the account and home-directory lines for `$USER`, and applies the matching Home Manager configuration.

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was just installed, open a new terminal and run the command again. The script requires the Determinate daemon. It configures system-level substituters and trusted-user access, then handles the Clash Verge proxy gate before the full switch.

### Existing Nix installation

Clone or otherwise obtain the repository, ensure flakes and the Nix command are enabled, and run the output matching the host:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After the first successful activation, use `just switch` for normal updates. On macOS, grant App Management permission to the terminal running activation when requested.

## Bootstrap Notes

The script accepts `DOTNIX_DIRECT=1` to remove proxy environment variables and skip daemon proxy routing. Without it, uncached downloads use the proxy in [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix). If no proxy is listening, bootstrap installs or opens Clash Verge first and stops so a subscription and node can be configured.

When an existing daemon already contains proxy routing but Clash is down, bootstrap explains how to start the existing app or rerun directly. The full switch installs the configuration from the temporary source and removes that source on exit; it does not require a local clone or the `git` command.

> **Warning:** A proxy-enabled machine needs Clash Verge running for uncached downloads. Use the direct-mode command only when direct access is appropriate.
