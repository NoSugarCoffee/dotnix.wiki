## Installation

### New macOS machine

Run the bootstrap command from [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md):

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Determinate Nix when it is missing, then downloads the repository, injects the current `$USER` and `$HOME` into a temporary copy, selects the machine architecture, and applies the matching Home Manager configuration. If Nix was just installed, open a new terminal and run the command again.

### Existing Nix installation

From a checkout, select the username exported by the flake and the host system:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

Use the line matching the host. Once `just` is available, `just switch` selects the current architecture automatically.

## Bootstrap Notes

[scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) only accepts Darwin hosts and maps `arm64` to `aarch64-darwin` and `x86_64` to `x86_64-darwin`. It requires the Determinate Nix daemon; an unrelated Nix installation is rejected because the script configures `/etc/nix/nix.custom.conf`.

On mainland-China networks it adds TUNA and USTC substituter mirrors, the project cache, trusted users, and the daemon proxy configuration. If Clash Verge is unavailable, it can install and open Clash first, then stop so a subscription and node can be configured. `DOTNIX_DIRECT=1` skips proxy routing and clears proxy environment variables; use it when direct downloads are intended.

The script uses a temporary directory and removes it on exit. It does not clone the repository or require the `git` command.
