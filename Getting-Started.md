## Installation

### New macOS machine

Run the bootstrap command from a terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script verifies macOS and the CPU architecture, installs Determinate Nix when needed, downloads a temporary copy of the flake, injects `$USER` and `$HOME`, configures caches, and applies the matching Home Manager configuration. If Nix was just installed, open a new terminal and rerun the command.

When Clash Verge is not already available or running, bootstrap may install and open it first, then stop so its subscription can be imported. Use `DOTNIX_DIRECT=1` to bypass proxy setup when direct downloads are appropriate.

### Existing Nix installation

From a checkout with flakes enabled, select the target explicitly:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After `just` is available, use `just switch` for normal activation.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) avoids requiring `git`: it downloads the selected branch as a tarball, runs `scripts/inject-account.sh`, and removes the temporary directory on exit. The generated target is `${USER}-${system}`.

On macOS, the script configures binary-cache mirrors, the NoSugarCoffee cache, trusted-user settings, and the Nix daemon proxy when required. It supports recovery from a stopped Clash instance and clears shell proxy variables when `DOTNIX_DIRECT=1` is set.
