## Prerequisites

Use Determinate Nix on macOS. The bootstrap script requires macOS, a supported `arm64` or `x86_64` CPU, and a writable account home. Existing Nix users can use the flake directly with experimental `nix-command` and `flakes` enabled.

## New macOS machine

Run the one-line bootstrap:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was just installed, open a new terminal and run it again. If the configured Clash proxy is unavailable, either start Clash Verge and retry, or explicitly choose direct downloads with `DOTNIX_DIRECT=1` and unset inherited proxy variables as shown in the project README.

## Existing Nix installation

Run the Home Manager app for the current target:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

Afterward, use `just switch` from the checkout. On macOS, grant the terminal App Management permission required by Home Manager activation.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) detects the architecture, installs Determinate Nix when absent, downloads a tarball without requiring Git, and injects `$USER` and `$HOME` into a temporary copy. It configures cache mirrors and the NoSugarCoffee cache, waits for the daemon, and selects a proxy plan.

Without a listening proxy it installs and opens Clash Verge first, then stops so a subscription can be imported. `DOTNIX_DIRECT=1` skips proxy routing and removes an existing proxy daemon setting. The script rejects non-macOS systems, unsupported architectures, and non-Determinate Nix installations.
