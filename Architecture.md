## Design

dotnix combines pinned Nix flake inputs with Home Manager modules. `flake.nix` selects one account name and evaluates configurations for Linux, Apple Silicon macOS, and Intel macOS. `home.nix` imports every directory under `apps/`, so each application module contributes packages and its related settings or activation behavior.

The evaluation path is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["System package sets"]
  Packages --> Overlay["Platform overlay"]
  Overlay --> Home["Home Manager configuration"]
  Apps["apps modules"] --> Home
  Home --> Activation["Packages and activation"]
```

The main inputs are [nixpkgs](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), the Darwin package set, `nixpkgs-unstable` for selected newer packages, [home-manager](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [llm-agents](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), and [nur-packages](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Their exact revisions and hashes are recorded in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

The overlay exposes `pkgs.nosugarcoffee` from the NUR input, selects `macshot` and `code-cursor` from the appropriate nixpkgs set, and prefers the llm-agents `codex` package. System-specific availability is filtered during evaluation rather than replaced with local derivations.

The account name is defined once in `flake.nix`; home paths are `/home/<user>` on Linux and `/Users/<user>` on macOS. The bootstrap script can rewrite that account in a throwaway checkout for a new machine.

## Supported Systems

The flake evaluates `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Darwin systems use `nixpkgs-darwin`; Linux uses the regular `nixpkgs` input. The unstable package set is not evaluated on Intel macOS because the current unstable input does not support that platform.

`llm-agents` packages are included only when the selected system provides them. Intel macOS therefore omits agents that have no Intel build. The overlay similarly keeps Intel-compatible packages from the stable Darwin set and filters NUR packages by host availability. Application bundles with system extensions are placed in `/Applications` during macOS activation; other bundles go to Home Manager’s application directory. See [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
