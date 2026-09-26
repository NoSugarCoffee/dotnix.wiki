## Prerequisites

An existing Nix installation is sufficient. The configuration uses the `nix` command with flakes enabled and targets the username declared in `flake.nix`. On macOS, move aside an existing hand-written `~/.zshrc` before the first switch because Home Manager manages it.

## Existing Nix Installation

From a clone of the repository, run the matching target:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After the first activation, use `just switch` for normal updates.

## Bootstrap Notes

[`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is the no-clone macOS path. It validates that it is running on macOS, installs Determinate Nix when `nix` is absent, optionally configures mainland-China substituters and trusted-user settings, evaluates `.#username`, derives the host architecture, and invokes the matching Home Manager app target.

If the Nix installer finishes during the same shell session, open a new terminal and run the bootstrap command again so the newly installed command is on `PATH`.
