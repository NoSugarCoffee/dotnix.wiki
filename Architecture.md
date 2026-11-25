## Flake Composition

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) pins stable `nixpkgs` and `home-manager` to the 26.05 release line, uses a Darwin-specific 26.05 package set, and imports `nixpkgs-unstable` only where newer packages are needed. The lock file records each input and its transitive revisions.

`mkPkgs` selects `nixpkgs-darwin` for macOS and `nixpkgs` for Linux, enables unfree packages, and applies `extraPackagesOverlay`. The overlay exposes the `nosugarcoffee` package namespace and selects `macshot`, `code-cursor`, and `codex` from stable or unstable according to platform.

The resulting Home Manager configuration receives the selected package set, account name, home directory, and platform-available AI packages. The `home.nix` module imports every directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), so each app module contributes its packages and settings.

This flow shows how inputs become a platform-specific user environment.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform package set"]
  Packages --> Overlay["Extra package overlay"]
  Overlay --> Home["Home Manager configuration"]
  Apps["apps modules"] --> Home
  Home --> Outputs["Home configurations and activation"]
```

## Supported Systems

The flake exposes these targets:

| System | Package base | Platform behavior |
| --- | --- | --- |
| `x86_64-linux` | `nixpkgs` 26.05 | Linux packages, services, and CLI tooling |
| `aarch64-darwin` | `nixpkgs-darwin` 26.05 | macOS apps, launchd agents, and Apple Silicon packages |
| `x86_64-darwin` | `nixpkgs-darwin` 26.05 | Intel-compatible subset; unstable packages that cannot evaluate here are avoided |

`llm-agents.nix` packages are filtered by availability, so unsupported agents are omitted instead of being built locally. The same pattern applies to packages in the NoSugarCoffee overlay.
