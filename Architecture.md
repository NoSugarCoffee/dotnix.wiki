## Design

dotnix is a flake-driven Home Manager configuration. The root flake selects the package set for each target, overlays packages from the external sources, and creates a Home Manager configuration that imports the app modules.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform package set"]
  Packages --> Overlay["Extra package overlay"]
  Overlay --> Home["Home Manager configuration"]
  Home --> Apps["apps modules"]
  Apps --> Activation["User environment and activation"]
```

The root configuration exposes a username, system-specific Home Manager configurations, a Home Manager app, and a development shell. App modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) provide packages and program configuration; [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports them and handles shared activation behavior.

## Inputs and package selection

The flake pins stable nixpkgs, a Darwin-specific nixpkgs branch, nixpkgs-unstable, Home Manager, [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix), and [`nur-packages`](https://github.com/NoSugarCoffee/nur-packages). Home Manager follows the stable nixpkgs input. The agent and NUR inputs retain their own pins so their binary caches match the package builds.

For each target, `mkPkgs` imports `nixpkgs-darwin` on Darwin and `nixpkgs` on Linux, with unfree packages enabled and the `extraPackagesOverlay` applied. The overlay exposes the `nosugarcoffee` package namespace, selects `macshot` and `code-cursor` according to the target, and prefers the `codex` package from `llm-agents` when available.

## Configuration generation

`mkHomeConfiguration` derives the home directory from the target OS and passes the filtered agent package list, optional Pi package, username, and home directory to Home Manager. `homeConfigurations` covers x86_64 Linux, aarch64 Darwin, and x86_64 Darwin; the unnamed configuration aliases the default Linux account. The flake also exposes per-system `apps` and `devShells`.

## Supported Systems

The declared targets are:

| Target | Package base | Notable behavior |
| --- | --- | --- |
| `x86_64-linux` | `nixpkgs` 26.05 | Linux Home Manager configuration; agent packages are included when shipped for the system. |
| `aarch64-darwin` | `nixpkgs-darwin` 26.05-darwin | Apple Silicon macOS configuration with Darwin app and launchd behavior. |
| `x86_64-darwin` | `nixpkgs-darwin` 26.05-darwin | Intel macOS configuration; the unstable import is avoided because current nixpkgs-unstable does not evaluate there. |

`llm-agents.nix` packages are filtered by attribute availability. Its `pi` package is passed separately and is omitted when unavailable; the agent input currently has no x86_64-Darwin package set. NUR packages are selected from its per-system package set or from its overlay filtered for the host platform.

The current dependency revisions are recorded in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock), including the `llm-agents` revision refreshed by the latest automated flake update.
