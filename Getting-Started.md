## Installation

For a new Mac without Nix, run the bootstrap script:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Determinate Nix when necessary, downloads a temporary copy of the flake, injects the current account, configures caches and proxy handling, and applies the matching Darwin Home Manager configuration. If Nix was just installed, open a new terminal and run the command again.

For an existing Nix installation, run Home Manager directly with the target for the current platform:

```sh
# Linux
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"

# Apple Silicon Mac
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"

# Intel Mac
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After the first activation, use `just switch`.

## Bootstrap Notes

The macOS script is intentionally usable through `curl | bash`: it needs no local clone or Git installation. It rejects non-macOS systems, maps `arm64` to `aarch64-darwin` and `x86_64` to `x86_64-darwin`, and rewrites the account and home-directory lines in a throwaway source copy.

On a fresh machine, the script configures TUNA and USTC mirrors, the NoSugarCoffee cache, and trusted-user settings. It checks the Clash Verge proxy before the full switch. If no proxy is available, it installs and opens Clash Verge first, then asks for a rerun. Set `DOTNIX_DIRECT=1` to skip proxy routing and use direct downloads.

The implementation is in [scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh).
