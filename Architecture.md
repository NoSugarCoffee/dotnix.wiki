dotnix combines pinned flake inputs with a Home Manager module assembled from one module directory per application.

## Evaluation flow

The main inputs are nixpkgs 26.05, Home Manager 26.05, `pi.nix`, nixpkgs-unstable, and `llm-agents.nix`. `mkPkgs` enables unfree packages, applies the local overlay, and adds the Pi overlay. Each supported system is passed to `mkHomeConfiguration`, which selects the platform home directory and exposes the account and agent package list to Home Manager.

The configuration imports every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) automatically. A module can add packages, files, launch agents, activation actions, or platform gates. Local derivations are explicitly connected by `localPackagesOverlay` in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Pkgs["nixpkgs plus overlays"]
  Pkgs --> Config["Home Manager configuration"]
  Apps["apps modules"] --> Config
  Config --> Activation["Packages and activation"]
  Activation --> Desktop["User home and macOS app copies"]
```

## Supported Systems

- `x86_64-linux`: Linux CLI and desktop packages, including the Linux Tailscale daemon package.
- `aarch64-darwin`: Apple Silicon macOS configuration, including macOS application bundles and local Darwin packages.
- `x86_64-darwin`: Intel macOS configuration. `llm-agents.nix` packages are filtered because that input does not provide packages for this target.

Modules use `lib.meta.availableOn` or explicit platform checks to avoid evaluating unavailable packages. macOS-only bundles are copied to `~/Applications/Home Manager Apps`; an app containing `Contents/Library/SystemExtensions` is copied to `/Applications so macOS can activate its extension. Linux and macOS also differ in home directory, launchd behavior, and package availability.

The account attribute is exposed as `.#username`. The normal `homeConfigurations` outputs are `(username)-x86_64-linux`, `(username)-aarch64-darwin`, and `(username)-x86_64-darwin`.
