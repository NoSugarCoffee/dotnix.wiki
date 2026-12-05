## System Design

dotnix is a flake-driven Home Manager configuration. `flake.nix` selects the package set for each target, applies an overlay for packages supplied by the external inputs, and constructs a Home Manager configuration with the account and platform paths. The single `home.nix` module imports every directory under `apps/`, so an app module carries its packages, configuration, activation, and launch services together.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform package set and overlay"]
  Packages --> Home["Home Manager configuration"]
  Home --> Apps["apps modules"]
  Apps --> Environment["Packages settings and services"]
```

The flake keeps the main nixpkgs inputs independent where binary compatibility matters: `home-manager` follows the stable nixpkgs input, while `llm-agents` and `nur-packages` retain their own pins so their published caches remain usable. Home Manager receives `llmAgentsPackages` and the optional `piPackage` through `extraSpecialArgs`.

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines inputs, overlays, systems, and outputs. [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports the app modules and contains shared activation behavior.

## Supported Systems

| Target | Package base | Platform behavior |
|---|---|---|
| `x86_64-linux` | `nixpkgs` 26.05 | Linux packages and services; the Linux Home Manager path is `/home/<user>`. |
| `aarch64-darwin` | `nixpkgs-darwin` 26.05 | macOS app copying, launchd agents, and packages from the external caches. |
| `x86_64-darwin` | `nixpkgs-darwin` 26.05 | Uses stable 26.05 attributes where unstable has no Intel evaluation; packages absent on Intel are omitted. |

`nixpkgs-unstable` supplies selected newer packages such as `macshot`, `code-cursor`, and `codex` on non-Intel systems. The `llm-agents` set is filtered by target, so unsupported agent packages are skipped rather than locally rebuilt. The current lock revisions are recorded in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).
