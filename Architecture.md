## System Design

dotnix composes pinned nixpkgs and Home Manager inputs with two external package sources. `flake.nix` selects a package set per target system, applies an overlay, and creates a Home Manager configuration that imports every directory under `apps/` through [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["System package overlay"]
  Overlay --> Packages["Platform package set"]
  Packages --> HM["Home Manager configuration"]
  Apps["apps modules"] --> HM
  HM --> Activation["Activation package"]
```

The `username` value in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) drives configuration names and home directories. The `systems` list exposes `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin` outputs.

## Supported Systems

| Target | Package base | Notable behavior |
|---|---|---|
| `x86_64-linux` | nixpkgs 26.05 | Linux CLI and desktop packages; Tailscale provides the CLI and daemon. |
| `aarch64-darwin` | nixpkgs 26.05-darwin | macOS apps, system-extension placement, and Apple Silicon packages. |
| `x86_64-darwin` | nixpkgs 26.05-darwin | Intel-compatible subset; packages absent from Intel are skipped or built through the compatible overlay. |

The unstable nixpkgs import is kept inside non-Intel branches because the current unstable set does not evaluate on Intel macOS. `llm-agents` packages are selected only when the input ships them for the target system.
