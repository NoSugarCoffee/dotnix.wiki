The flake combines pinned nixpkgs and Home Manager inputs with selected unstable packages, the pi overlay, and llm-agents packages. A platform-specific package set is passed to one shared Home Manager module, which filters packages by host availability and enables Darwin-only services when appropriate.

This is the main evaluation flow:

```mermaid
flowchart LR
  I[Locked inputs] --> P[Platform package set]
  P --> O[Local overlay]
  O --> H[Home Manager module]
  H --> A[Activation package]
  H --> L[Platform launch agents]
```

## Inputs and overlays

[nixpkgs](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) is pinned to the 26.05 release, with Home Manager following that nixpkgs revision. `nixpkgs-unstable` supplies newer packages such as `macshot`, `code-cursor`, and Darwin Albert. The `pi.nix` overlay supplies `pi-coding-agent`; `llm-agents.nix` supplies packages that are unavailable or late in nixpkgs.

The local overlay calls derivations under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) and overrides Scroll Reverser to remove AppleDouble files that invalidate its macOS bundle seal.

## Supported Systems

- `x86_64-linux`: shared packages and Linux-compatible local packages.
- `aarch64-darwin`: shared packages plus Apple Silicon macOS applications.
- `x86_64-darwin`: shared packages plus Intel macOS applications where pins exist.

`homeConfigurations` exposes the generic Linux username target and explicit targets suffixed with each system. `lib.filter (lib.meta.availableOn ...)` prevents incompatible packages from entering a host profile. Darwin additionally enables Google Chrome and Colima, while launchd agents start Albert, Scroll Reverser, and Colima at login.
