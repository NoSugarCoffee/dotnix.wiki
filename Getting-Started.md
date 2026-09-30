## Prerequisites

The repository supports Linux and macOS on the systems listed in [[Supported Systems|Architecture#Supported-Systems]]. A working network connection is needed to fetch the flake and packages. On macOS, the bootstrap path uses the Determinate Systems installer and requires interactive `sudo` for system Nix configuration.

## Installation

For a new macOS machine, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script validates that it is running on macOS, maps `arm64` or `x86_64` to the matching Darwin target, installs Nix when absent, and evaluates the flake's exported username before invoking Home Manager. If Nix was newly installed, open a new terminal and run the command again.

With Nix already installed, run the first switch from a checkout:

```sh
nix run .#home-manager -- switch --flake .#liangliangdai
# or
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin
```

Use the target matching the machine. After the first activation, `just switch` derives the username and architecture automatically.

## Bootstrap Notes

The [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) fetches the flake directly from GitHub, so a local clone and git executable are not required. It optionally adds SJTU, TUNA, and USTC binary-cache mirrors to Determinate Nix's `/etc/nix/nix.custom.conf`, adds the invoking user to `extra-trusted-users`, restarts the daemon when those settings change, and runs the matching Home Manager app.

The script is macOS-only and exits for unsupported architectures. Future updates can be applied with `just switch` or the equivalent `nix run` command shown above.
