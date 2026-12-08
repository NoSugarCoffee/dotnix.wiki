## Overview

dotnix is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, shell setup, application configuration, agent settings, and platform services in one version-controlled configuration, pinned to the 26.05 nixpkgs and Home Manager releases.

Supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. The flake selects Darwin packages separately, skips packages unavailable on Intel macOS, and exposes matching Home Manager configurations.

For installation, see [[Getting Started]]. For routine changes, see [[Operations]].

## Quick Reference

- First macOS setup: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash` ([bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh)).
- Existing Nix: `nix run .#home-manager -- switch --flake .#$(nix eval --raw .#username)-<system>` ([README](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md)).
- Apply daily changes: `just switch` ([justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile)).
- Inspect or validate: `just build`, `just generations`, `just show`, and `just test`.
- Update inputs: `just update`; use `just nix-proxy` only when the macOS Nix daemon needs Clash routing.
