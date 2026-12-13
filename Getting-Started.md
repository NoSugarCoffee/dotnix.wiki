## Prerequisites

The configuration supports x86_64 Linux, Apple Silicon macOS, and Intel macOS. A new Mac uses the Determinate Nix installer through the bootstrap script. An existing Nix installation needs flakes and the `nix-command` feature enabled.

## New macOS machine

Run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Nix if needed, then asks for a new terminal before the next run. It downloads the repository as a temporary tarball, injects the current account, configures caches and proxy handling, and applies the matching Home Manager configuration.

If no proxy is available, use `DOTNIX_DIRECT=1` with the proxy variables removed from both `curl` and the piped shell. The complete recovery command is maintained in [`README.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).

## Existing Nix installation

From a checkout, select the output matching the host:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

Use only the applicable command. Thereafter, `just switch` chooses the account and architecture automatically.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only and rejects other systems or unsupported architectures. It requires the Determinate daemon, adds cache mirrors and trusted-user settings, and may install/open Clash Verge before the full switch when uncached downloads require a proxy. `DOTNIX_DIRECT=1` bypasses that proxy gate and removes daemon proxy routing.
