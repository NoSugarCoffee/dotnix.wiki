The configuration is a Home Manager module assembled by a Nix flake. The flake creates package sets per target system, applies a local overlay, and passes the selected username, home directory, and optional Claude Desktop package into [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).

```mermaid
flowchart LR
  Inputs[Flake inputs] --> Pkgs[Per-system package set]
  Overlay[Local package overlay] --> Pkgs
  Pkgs --> Home[Home Manager module]
  Target[System target] --> Home
  Home --> Activation[Activation package]
  Activation --> Environment[User environment]
```

`nixpkgs` supplies the stable base and `nixpkgs-unstable` supplies selected packages such as Albert, macshot, and Cursor. Home Manager follows the stable nixpkgs input. The Claude Desktop flake keeps its own older nixpkgs because its build still depends on the removed `nodePackages.asar`.

## Supported Systems

The flake exposes `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Linux receives nixpkgs desktop packages such as CopyQ, Clash Verge Rev, and OBS Studio, plus Claude Desktop when the external input has a package for that system. macOS receives the Darwin repackages and GUI tools listed in [[Local Packages]].

The Home Manager module derives `/home/<username>` on Linux and `/Users/<username>` on Darwin. Platform checks use `stdenv.isLinux` and `stdenv.isDarwin`, so platform-specific packages do not enter the other system's closure.

The overlay also fixes packaging gaps: it repacks official Darwin applications, imports selected unstable packages, and overrides Scroll Reverser to remove AppleDouble sidecars that break Gatekeeper. See [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) for the complete overlay.
