## System Design

dotnix exposes Home Manager configurations, a Home Manager app, and a development shell from `flake.nix`. The selected system chooses stable nixpkgs for Linux or the Darwin-specific 26.05 pin for macOS, then applies an overlay for packages supplied by [[External Package Sources]].

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Overlay["Platform overlay"]
  Overlay --> Pkgs["System package set"]
  Pkgs --> Modules["Home Manager app modules"]
  Modules --> Config["Home configuration"]
  Config --> Target["Linux or macOS target"]
```

`home.nix` imports every directory under `apps/`, so an app module owns its package, configuration, activation, and services. Shared behavior lives in `lib/`; the module also handles shell setup, agent settings, Nix garbage collection, and macOS app placement.

## Supported Systems

| Target | Package base | Platform behavior |
|---|---|---|
| `x86_64-linux` | nixpkgs 26.05 | Linux packages and system services |
| `aarch64-darwin` | nixpkgs 26.05 Darwin | macOS apps, launchd, and cached external packages |
| `x86_64-darwin` | nixpkgs 26.05 Darwin | Intel-compatible fallback; packages unavailable on Intel are omitted or built locally |

The `nixpkgs-unstable` overlay is kept out of Intel evaluation where necessary. AI packages are filtered by target availability, and Pi is passed separately because its supported systems differ.
