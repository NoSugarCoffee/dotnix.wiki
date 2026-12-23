## Prerequisites

The macOS bootstrap path requires macOS, a supported `arm64` or `x86_64` CPU, and the Determinate Nix daemon. Existing Nix users need flakes and `nix-command` enabled. The configured account is derived from `$USER` on a fresh macOS bootstrap; a normal checkout otherwise uses the username declared in `flake.nix`.

## New macOS Machine

Run the bootstrap script from a terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix is installed by that command, open a new terminal and run it again. The script downloads a temporary source copy, rewrites the account and home-directory lines for the current user, configures the Determinate daemon, and applies the architecture-specific Home Manager configuration.

When the configured proxy is unavailable, bootstrap installs or opens Clash Verge first and pauses so a subscription and node can be selected. Use `DOTNIX_DIRECT=1` when downloads should go directly; unset shell proxy variables when piping the recovery command.

## Existing Nix Installation

From a checkout, select the target matching the host:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After `just` is available, use `just switch` for subsequent activations. The full procedure is implemented in [`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh); the README contains the direct-mode command and machine-local caveats.

## Bootstrap Notes

Bootstrap adds China mirrors and the NoSugarCoffee cache to the system daemon configuration, marks the current user trusted so user substituter ordering works, and optionally configures the build-time proxy. It does not modify the checkout: the downloaded tarball is rewritten in a temporary directory and removed on exit.
