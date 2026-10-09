## Prerequisites

The flake supports Linux and macOS hosts with Nix. The macOS bootstrap installs Determinate Nix when necessary; existing Nix installations can invoke the flake directly. On macOS, move an existing `~/.zshrc` aside because zsh is managed; put local additions in the untracked `~/.zshrc-local`.

## New macOS machine

Run the bootstrap command from the repository README. It evaluates the username from the flake, selects the current Darwin architecture, and runs the matching Home Manager target:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was installed during this run, open a new terminal and run the command again so the Nix environment is available.

## Bootstrap Notes

[scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only and checks for `arm64` or `x86_64`, installs Determinate Nix if `nix` is absent, optionally configures SJTU/TUNA/USTC substituters, and obtains the target username with `nix eval --raw .#username`. It invokes `nix run .#home-manager -- switch --flake .#<username>-<architecture>-darwin`.

## Existing Nix installation

From a checkout, run the target matching the host:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After the first successful switch, use `just switch` for normal updates. A JetBrains license is required for IntelliJ IDEA Ultimate, and macOS GUI applications are linked through Home Manager.
