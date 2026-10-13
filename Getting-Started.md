## Prerequisites

A supported macOS or Linux system and a working Nix installation are required. The flake uses nixpkgs/Home Manager 26.05 and permits unfree packages. On macOS, the first switch may need App Management permission for the terminal running Home Manager.

## Existing Nix installation

From a checkout:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-linux

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After the first switch, `just switch` selects the target from the current OS and architecture. Forks should change `username` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); target names and home paths follow it automatically.

## Applying future changes

Pull or update the checkout, then run `just switch`. Build first with `just build` when an activation preview is preferable.

## Bootstrap Notes

For a new Mac, the bootstrap script can be run without a local clone or Git:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script verifies Darwin, maps `arm64` to `aarch64-darwin` and `x86_64` to `x86_64-darwin`, evaluates `.#username`, and forms the matching Home Manager target. If Nix is absent, it runs the Determinate Systems installer, asks for a new terminal, and exits so PATH can refresh.

With Nix present, it idempotently adds mainland-China binary-cache mirrors and the current user to `extra-trusted-users` in `/etc/nix/nix.custom.conf`, restarts `nix-daemon` if needed, and runs the remote Home Manager switch. These system-level edits require an administrator password.

Source: [scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh).
