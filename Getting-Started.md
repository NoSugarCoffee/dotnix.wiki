## Prerequisites

macOS bootstrap requires a supported Mac, `curl`, and an account with permission to install Determinate Nix and edit the system Nix configuration. Existing Nix users need flakes and `nix-command` enabled. The configured account name is `username` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

## Existing Nix installation

Run the configuration for the current system:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

Select the command matching the host. After the first switch, `just switch` detects the architecture and runs the same workflow.

## Bootstrap Notes

For a new Mac, download and run [bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh):

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script verifies macOS and the CPU architecture, installs Determinate Nix if needed, downloads a temporary source archive, injects `$USER` and `$HOME`, configures mirrors and the NoSugarCoffee cache, and applies the matching Home Manager output. If Nix was newly installed, open a new terminal and rerun it.

By default, uncached downloads use the Clash proxy declared in [lib/proxy.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix). If no proxy is available, bootstrap installs and opens Clash Verge first, then stops for a subscription import. Use `DOTNIX_DIRECT=1` to bypass proxy routing.
