## Prerequisites

The configuration targets a user named `liangliangdai` by default. Forks should change `username` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and the Git identity settings in `home/home.nix`. macOS activation may require the terminal to have App Management permission; Linux requires a working Nix installation.

## Existing Nix installation

From a checkout, run the Home Manager app for the matching target:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After `just` is available, `just switch` derives the target from the host OS and architecture.

## Bootstrap Notes

The macOS bootstrap is intended for a new machine and does not require a local clone or Git. It validates Darwin and the CPU architecture, evaluates `github:NoSugarCoffee/dotnix#username`, and selects the corresponding Darwin target. If Nix is missing, it runs the Determinate installer and exits with instructions to open a new terminal and rerun the command.

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

With Nix present, the script adds optional SJTU, TUNA, and USTC binary-cache mirrors to `/etc/nix/nix.custom.conf`, ensures the current user is trusted, restarts the daemon when that file changes, and runs the Home Manager switch. The system-level edits use `sudo`; future switches are declarative and use the generated user configuration.
