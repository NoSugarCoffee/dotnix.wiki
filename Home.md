dotnix is a reproducible Home Manager configuration for a personal Linux and macOS desktop. The flake keeps packages, dotfiles, shell behavior, and tool configuration version-controlled and applies the result with Home Manager.

The configuration targets x86_64 Linux, aarch64 macOS, and x86_64 macOS. It provides AI tooling, terminals, editors, runtimes, clipboard and translation utilities, and platform-specific GUI applications.

See [[Getting Started]] for installation and [[Operations]] for routine commands.

## Quick Reference

- First switch on Linux: `nix run .#home-manager -- switch --flake .#liangliangdai`
- First switch on Apple Silicon: `nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin`
- First switch on Intel macOS: `nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin`
- Daily apply: `just switch`
- Inspect outputs: `just show`
- Build without activation: `just build`

The package overview is maintained in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md), while target selection is defined in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).
