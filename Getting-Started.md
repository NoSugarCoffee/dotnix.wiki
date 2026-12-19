## Installation

### New macOS machine

Run the bootstrap script from a terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

It validates Darwin and the CPU architecture, installs Determinate Nix if needed, and applies the matching Home Manager configuration. If Nix was just installed, open a new terminal and rerun the command. If the configured Clash proxy is unavailable, use `DOTNIX_DIRECT=1` with shell proxy variables unset as shown in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).

### Existing Nix installation

From a checkout, select the system explicitly:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After `just` is available, use `just switch` for subsequent activations.

## Bootstrap Notes

[scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) downloads a branch tarball without requiring Git, rewrites the account and home-directory lines in a temporary copy, configures binary caches and trusted-user settings, and prepares the Nix daemon proxy. It installs Clash Verge first when necessary, then switches the `${USER}-${system}` target and removes the temporary source on exit.

`DOTNIX_DIRECT=1` clears proxy environment variables and skips the daemon proxy configuration path. The script requires Determinate Nix when Nix is already installed because its system configuration is written to `/etc/nix/nix.custom.conf`.
