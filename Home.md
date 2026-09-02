dotnix is a declarative Home Manager flake for a personal Linux and macOS development environment. It manages packages, shell configuration, terminal tools, AI coding tools, application settings, and selected login agents.

## Quick Reference

The flake supports `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The username is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and is used to derive configuration names and home directories.

For a new Mac, run the [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh). With Nix already installed, use `nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin` on Apple Silicon or the matching target. After `just` is available, `just switch` applies the current platform configuration.

See [[Getting Started]] for installation and [[Operations]] for routine commands.

## Managed Environment

The [Home Manager module](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) installs CLI and GUI tools, writes Codex configuration, merges portable Claude Code settings, configures zsh and session paths, and provisions macOS LaunchAgents. Python comes from nixpkgs; Go, Node, Java, and Maven are maintained by asdf. Git identity and machine-specific shell additions remain local.
