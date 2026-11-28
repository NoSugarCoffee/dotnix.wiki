## System Design

The flake selects a package set for each target, overlays packages from the external sources, and passes the resulting package set and account paths to one Home Manager module. `home.nix` imports every directory under `apps/`, so an app module is enabled by adding a directory.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform package set"]
  Extra["External package overlays"] --> Packages
  Packages --> Config["Home Manager configuration"]
  Config --> Modules["home.nix and apps modules"]
  Modules --> Activation["Packages settings and activation"]
  Activation --> Desktop["Linux or macOS home"]
```

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines `nixpkgs`, the Darwin package branch, unstable packages, Home Manager, `llm-agents`, and `nur-packages`. Darwin uses `nixpkgs-darwin`; Linux uses the main `nixpkgs` input. Unfree packages are enabled for both.

The overlay exposes `pkgs.nosugarcoffee`, and selectively takes newer `macshot`, `code-cursor`, and `codex` packages from unstable. On Intel Darwin, unstable is not evaluated; the overlay keeps compatible 26.05 attributes and omits packages unavailable on that target.

`mkHomeConfiguration` derives `/Users/<user>` or `/home/<user>`, filters AI-agent attributes by system availability, and exports one configuration for each supported target. `home.nix` discovers app modules dynamically and handles shared activation, including macOS application placement.

## Supported Systems

| Target | Package base | Notable behavior |
|---|---|---|
| `x86_64-linux` | `nixpkgs` 26.05 | Linux packages and host-managed services such as `tailscaled` are expected. |
| `aarch64-darwin` | `nixpkgs-darwin` 26.05 | macOS applications and Apple Silicon cached packages are enabled. |
| `x86_64-darwin` | `nixpkgs-darwin` 26.05 | Unstable is avoided; unsupported external packages are skipped or built locally. |

On macOS, application bundles with system extensions are copied to `/Applications`; other bundles go to `~/Applications/Home Manager Apps`. See [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
