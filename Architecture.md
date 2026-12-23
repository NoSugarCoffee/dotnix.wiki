## Design

dotnix composes a platform-specific nixpkgs set with Home Manager. `flake.nix` selects `nixpkgs-darwin` for macOS and `nixpkgs` for Linux, adds an overlay for external packages, and constructs Home Manager configurations for each supported system. `home.nix` imports every directory under `apps/`, so an application module owns its packages and configuration while the root module provides shared activation behavior.

This is the high-level evaluation flow:

```mermaid
flowchart LR
  Inputs[Flake inputs] --> Pkgs[Platform package set]
  Pkgs --> Overlay[External package overlay]
  Overlay --> HM[Home Manager configuration]
  Apps[apps modules] --> HM
  HM --> Profile[User profile and activation]
```

The configuration uses one username value for home directories, configuration names, CI expressions, and bootstrap. It exposes `homeConfigurations` for Linux, Apple Silicon macOS, and Intel macOS, plus pull-request configurations that substitute expensive packages with CI stubs.

## Supported Systems

| System | Package base | Notable behavior |
|---|---|---|
| `x86_64-linux` | `nixpkgs` 26.05 | Linux applications and services; Home Manager home is `/home/<user>` |
| `aarch64-darwin` | `nixpkgs-darwin` 26.05 | Full macOS app set, including Apple Silicon-only utilities |
| `x86_64-darwin` | `nixpkgs-darwin` 26.05 | Intel-compatible subset; packages absent from upstream are omitted or built locally |

On Intel macOS, nixpkgs-unstable is not evaluated because it no longer supports that target. The overlay retains stable attributes there; on other systems it supplies newer `macshot` and `code-cursor` packages. See [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
