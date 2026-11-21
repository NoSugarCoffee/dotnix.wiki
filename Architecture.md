## System Design

The flake selects a platform-specific package set, applies the local overlays, and passes the resulting package set plus account paths to one Home Manager configuration. `home.nix` imports every directory under `apps/`, so an app module normally needs only its own directory and configuration.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["Platform package set"]
  Packages --> Overlay["Local overlays"]
  Overlay --> Home["Home Manager configuration"]
  Apps["apps modules"] --> Home
  Home --> Activation["Profile and activation"]
```

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes Home Manager configurations, a Home Manager app, and a `just` development shell. Stable Linux packages use `nixpkgs`; Darwin uses `nixpkgs-darwin`; `nixpkgs-unstable` supplies selected newer packages where needed. The `pi` overlay is applied to every package set.

## Supported Systems

| Target | Package base | Notable behavior |
|---|---|---|
| `x86_64-linux` | `nixpkgs` 26.05 | Linux-only modules and services are selected by platform. |
| `aarch64-darwin` | `nixpkgs-darwin` 26.05 | macOS applications are copied into the Home Manager app directory or `/Applications` when a system extension requires it. |
| `x86_64-darwin` | `nixpkgs-darwin` 26.05 | The unstable overlay is avoided where it cannot evaluate; unavailable packages are omitted. |

`home.nix` supplies `/Users/<user>` on Darwin and `/home/<user>` on Linux, and automatically discovers app directories.
