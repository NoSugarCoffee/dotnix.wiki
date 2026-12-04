## System Design

dotnix is a flake that turns a small set of platform-aware package sets into Home Manager configurations. The root flake selects the package source for each target, applies an overlay for packages outside the stable set, and passes agent packages plus account paths into `home.nix`.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["Platform package sets"]
  Packages --> Overlay["Extra package overlay"]
  Overlay --> Home["Home Manager configuration"]
  Home --> Activation["Packages settings activation"]
  Activation --> Targets["Linux and macOS homes"]
```

The implementation is in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

The stable `nixpkgs` input serves Linux, while `nixpkgs-darwin` serves both macOS architectures. `nixpkgs-unstable` is imported only where needed for packages such as macshot, code-cursor, and codex; Intel macOS keeps the stable attributes because unstable evaluation is unsupported there.

The flake exposes `username`, Home Manager configurations for Linux, Apple Silicon macOS, and Intel macOS, plus a `just`-based development shell. `home.nix` imports every directory under `apps/`, so an app module contributes its packages, settings, launch services, and activation behavior.

## Supported Systems

| Target | Package base | Notable behavior |
|---|---|---|
| `x86_64-linux` | `nixpkgs` 26.05 | Linux packages and host-managed services such as `tailscaled` |
| `aarch64-darwin` | `nixpkgs-darwin` 26.05 | macOS app copies, launchd services, and available agent packages |
| `x86_64-darwin` | `nixpkgs-darwin` 26.05 | Uses stable attributes where unstable has no Intel evaluation; unsupported packages are omitted |

The lock file pins the current input revisions, including nixpkgs `478c8314`, Darwin nixpkgs `52927b39`, Home Manager `8427ce84`, llm-agents `6a857f7c`, and nur-packages `97e952cb` in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).
