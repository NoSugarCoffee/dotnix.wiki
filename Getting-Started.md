## Prerequisites

macOS bootstrap requires macOS, `curl`, and a supported architecture (`arm64` or `x86_64`). It installs Nix through the Determinate installer when Nix is absent. An existing Nix installation must be a Determinate installation because bootstrap configures its daemon through `/etc/nix/nix.custom.conf`.

Linux and already-installed macOS systems need Nix with flakes enabled and a checkout of the repository. The configured account is the `username` output from `flake.nix`.

## New macOS Machine

Run the one-line bootstrap:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was just installed, open a new terminal and run it again. Bootstrap downloads a temporary source archive, injects the current account, configures caches and (when needed) the daemon proxy, then applies the platform configuration. If no Clash Verge proxy is available, it may install and open Clash Verge first; import a subscription and rerun. Use `DOTNIX_DIRECT=1` to opt into direct uncached downloads.

## Existing Nix Installation

Use the matching system output:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After `just` is available, `just switch` is the normal day-to-day command. On macOS, approve requested application, VPN, Accessibility, and Screen Recording permissions as relevant to installed apps.

## Bootstrap Notes

[`bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) validates Darwin and architecture, adds mainland China and NUR caches, ensures the current user is trusted, and sources the daemon-proxy helper. It chooses a direct, enable, start-existing, tell-user, or install-Clash plan based on `DOTNIX_DIRECT`, daemon state, and whether Clash is listening. The temporary working directory is removed on exit.
