## Prerequisites

Use a supported target from [[Architecture#Supported-Systems|Architecture]]. On macOS, the bootstrap expects an interactive account and may need administrator approval for Nix installation and system configuration. A proxy-enabled setup uses the values in [lib/proxy.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix).

## New macOS Machine

Run the bootstrap script directly:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was just installed, open a new terminal and run it again. If Clash is unavailable, use `DOTNIX_DIRECT=1` to allow uncached downloads to go directly. The bootstrap otherwise installs or opens Clash Verge first, then applies the configuration.

## Existing Nix Installation

From a checkout, run the Home Manager app for the platform:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

Choose the command matching the host. After the first switch, `just switch` is the normal entry point.

## Bootstrap Notes

[scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) detects the current user and architecture, creates a temporary checkout when needed, injects the account into the flake copy, configures Nix, and runs the matching Home Manager switch. It preserves the repository’s declarative source while adapting the first application to the machine account.
