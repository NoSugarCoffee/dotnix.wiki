## Prerequisites

The bootstrap path requires macOS, a Determinate Nix installation, and a reachable network. It supports Apple Silicon and Intel Macs. Existing Nix users can use the explicit Home Manager commands below.

## Installation

For a new Mac, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If no proxy is available, use `DOTNIX_DIRECT=1` while clearing inherited proxy variables. If Nix was installed during the run, open a new terminal and run the command again.

With an existing Nix installation, select the configuration for the host:

```sh
# Linux
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
# Apple Silicon
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
# Intel Mac
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After the first switch, use `just switch` for normal updates. Move an existing `~/.zshrc` aside before the first activation; machine-local shell settings belong in `~/.zshrc-local`.

## Bootstrap Notes

`scripts/bootstrap-macos.sh` rejects non-macOS systems, determines the architecture, downloads the repository tarball without requiring Git, and uses `scripts/inject-account.sh` to rewrite the account and home directory in a temporary copy. It configures Determinate Nix's custom daemon settings, trusted users, binary caches, and optional proxy routing before running Home Manager.

When the configured proxy is unavailable, bootstrap installs and opens Clash Verge first, then stops so a subscription and node can be selected. Re-run it after the proxy is ready. `DOTNIX_DIRECT=1` skips proxy routing and removes an existing dotnix proxy setting.

Source: [bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh), [inject-account.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/inject-account.sh).
