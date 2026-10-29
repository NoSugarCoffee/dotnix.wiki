## Existing Nix Installation

From a checkout, run the target matching the host:

```sh
# Linux
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"

# Apple Silicon macOS
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"

# Intel macOS
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After installation, `just switch` derives the same configuration from `$USER`, architecture, and operating system.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is for macOS. It validates the architecture, installs Determinate Nix when needed, downloads a temporary source tarball without Git, injects the current account, configures cache mirrors and trusted-user settings, and applies the matching Darwin target.

The first run may stop after installing Clash Verge when no proxy is listening. Import a subscription, select a node whose mixed port matches `lib/proxy.nix`, and rerun. Set `DOTNIX_DIRECT=1` to skip proxy routing and use direct uncached downloads. If Nix was newly installed, open a new terminal and rerun the bootstrap command.

The script also handles the daemon proxy configuration used for uncached downloads. It removes proxy environment variables in direct mode and uses a temporary checkout, which is deleted after activation.
