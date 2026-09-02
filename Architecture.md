The configuration is a flake whose outputs are parameterized by system. Stable nixpkgs and Home Manager provide the base package set; unstable supplies selected newer packages; local derivations are injected through an overlay.

```mermaid
flowchart LR
  Inputs[Flake inputs] --> Overlay[Package overlay]
  Overlay --> Pkgs[System package set]
  Pkgs --> Module[Home Manager module]
  Module --> Config[Home configuration]
  Config --> Activation[Activation package]
```

## Flake Outputs

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exports `username`, one Home Manager configuration per target, a `home-manager` app, and a `just`-backed development shell. `mkHomeConfiguration` calculates `/home/<username>` on Linux and `/Users/<username>` on macOS, then passes the selected package set and platform values into [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).

The overlay packages local derivations, imports `macshot` and `code-cursor` from unstable, and removes AppleDouble files from Scroll Reverser.

## Supported Systems

Targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Linux receives CopyQ, nixpkgs Clash Verge and OBS, and Claude Desktop when the input exports it. macOS receives native application packages and Albert, Scroll Reverser, and Ping Island login agents.
