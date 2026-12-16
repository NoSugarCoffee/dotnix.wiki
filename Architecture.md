## Overview

dotnix is a Nix flake that evaluates one Home Manager configuration for Linux and both Intel and Apple Silicon macOS. The flake selects the platform package set, adds the repository’s overlays, and exposes a matching `homeConfigurations` target for each supported system.

The evaluation and activation path is:

```mermaid
flowchart LR
  I[Flake inputs] --> P[Platform selection]
  P --> O[Package overlays]
  O --> H[Home Manager configuration]
  H --> A[Activation package]
  A --> U[User environment]
```

## Flake Inputs and Outputs

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) pins stable Linux nixpkgs, a Darwin-specific nixpkgs branch, nixpkgs-unstable, Home Manager 26.05, `llm-agents`, and `nur-packages`. Home Manager follows the stable nixpkgs input; the two external package sources retain their own pins so their binary caches remain usable. The current revisions are recorded in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

The outputs include Home Manager apps, the configured username, one Linux and two Darwin home configurations, and a `just`-based development shell for every supported system. The username is the single input used to construct home paths and configuration attribute names.

## Supported Systems

The configuration targets:

| System | Package base | Notable behavior |
|---|---|---|
| `x86_64-linux` | `nixpkgs` 26.05 | Linux Home Manager configuration; host services such as `tailscaled` remain outside this repository. |
| `aarch64-darwin` | `nixpkgs-darwin` 26.05 | Full macOS app support, including packages and bundles supplied by the overlay. |
| `x86_64-darwin` | `nixpkgs-darwin` 26.05 | Uses the stable package attributes where unstable evaluation is unavailable; packages missing for Intel are omitted. |

The overlay imports nixpkgs-unstable only for non-Intel Darwin systems. It also filters external packages by availability, so an agent or app package that has no build for a selected system is skipped rather than re-created locally. Shared and platform-specific Home Manager behavior is assembled by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), which imports the modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps).
