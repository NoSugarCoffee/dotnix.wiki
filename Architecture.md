## Overview

dotnix is a Nix flake that composes pinned package inputs with Home Manager. The flake selects a system, builds an overlayed package set, and creates a per-user activation package from the modules imported by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

The main evaluation path is:

```mermaid
flowchart LR
  I["Pinned flake inputs"] --> P["System package set"]
  P --> H["Home Manager configuration"]
  H --> M["home.nix and apps modules"]
  M --> A["Activation package"]
  A --> E["Packages settings and app placement"]
```

`flake.nix` exposes Home Manager configurations, Home Manager apps, the username, and a development shell. `home.nix` discovers every directory under `apps/`, so an app module becomes part of the configuration by being added there.

## Platform Selection

The supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Home Manager uses `/home/<username>` on Linux and `/Users/<username>` on macOS. The username is defined once in `flake.nix` and is used to name configurations such as `<username>-aarch64-darwin`.

`mkPkgs` imports stable `nixpkgs` with unfree packages enabled, then applies the local external-package overlay and `pi.nix` overlay. The unstable package set is imported only where needed. Intel macOS keeps stable attributes because current nixpkgs-unstable does not evaluate there; packages unavailable on that platform are omitted by their modules.

#### Supported Systems

| System | Home path | Notable behavior |
|---|---|---|
| `x86_64-linux` | `/home/<username>` | Full Linux configuration; host services such as the Tailscale daemon remain system-managed. |
| `aarch64-darwin` | `/Users/<username>` | macOS app placement, launchd modules, and external packages built or cached for Apple Silicon. |
| `x86_64-darwin` | `/Users/<username>` | Uses stable attributes for Intel compatibility; unsupported packages are skipped. |

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines the inputs, systems, overlays, and outputs. [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports app modules and defines shared activation behavior.
