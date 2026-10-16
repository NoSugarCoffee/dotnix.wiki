dotnix is a reproducible Home Manager configuration for personal Linux and macOS environments. It declares packages, shell configuration, application settings, and selected activation tasks in one flake.

## What it provides

The supported targets are x86_64-linux, aarch64-darwin, and x86_64-darwin. The configuration manages CLI tools, terminal applications, development runtimes, AI-agent tools, browsers, network utilities, and desktop applications. Platform-specific modules are filtered so packages are installed only where their derivations are available.

The public package inventory is summarized in the repository's [managed-packages table](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#managed-packages).

## Quick path

- New macOS machine: follow [[Getting Started]].
- Existing installation: use [[Operations]] for `just switch`, builds, generations, tests, and updates.
- Package and platform design: see [[Architecture]] and [[Packages]].

The account name is centralized in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). The macOS bootstrap script can inject the current account into a temporary source copy, so a fresh machine does not need a local edit.

## Configuration model

Every directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is imported automatically by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Declarative settings are combined with deliberately machine-local state such as checkout-specific Git identity and selected writable AI-tool settings.
