## Overview

`dotnix` is a Home Manager flake for reproducible Linux and macOS desktops. It declares packages, application configuration, shell setup, launch agents, and activation behavior in version control. The supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

The username is defined once in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and is rewritten into a throwaway source copy by the macOS bootstrap path. After installation, `just switch` applies the matching configuration for the current user and architecture.

See [[Getting Started]] for installation, [[Packages]] for the managed software set, and [[Operations]] for the daily workflow.

## Quick Reference

- First macOS setup: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash`
- Apply configuration: `just switch`
- Build without activation: `just build`
- Inspect outputs: `just show`
- List generations: `just generations`
- Update inputs: `just update`
- Run tests: `just test`
- Configure the macOS Nix daemon proxy: `just nix-proxy` (requires `sudo`)

These recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). Proxy defaults and direct-mode behavior are in [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix).
