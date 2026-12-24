## Prerequisites

For a new macOS machine, use the bootstrap command below. It requires an interactive macOS account and may request administrator authorization for Nix daemon configuration. Existing Nix installations can use the flake directly; the configured account comes from `nix eval --raw .#username`.

## Installation

New macOS installation:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was installed during that run, open a new terminal and run the command again. On Linux or an existing macOS installation, clone the repository and run the platform-specific first switch:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
```

Use the matching target for the host. After activation, `just switch` is the normal update command.

## Bootstrap Notes

[scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) downloads a temporary source tree, installs the Determinate Nix installer when Nix is absent, rewrites the account and home-directory lines in a throwaway copy, configures trusted users and binary-cache mirrors, and invokes Home Manager for the host architecture.

The normal path expects Clash Verge to provide the configured proxy for uncached downloads. If no proxy is available, bootstrap installs and opens Clash Verge first, then stops so a subscription and node can be selected. Re-run afterward. Set `DOTNIX_DIRECT=1` to skip proxy setup and fetch directly. If the daemon is already configured for a proxy but nothing is listening, start Clash Verge or use the direct mode.
