## System Design

`flake.nix` imports stable nixpkgs 26.05, Home Manager 26.05, `pi.nix`, `llm-agents.nix`, and `nur-packages`. It builds a package set per target system, applies overlays, and constructs one Home Manager configuration per supported platform. The username and derived home directory are passed as module arguments.

The configuration uses stable nixpkgs for the base, imports nixpkgs-unstable only where needed, and adds the `pi.nix` overlay. `nur-packages` is exposed as `pkgs.nosugarcoffee`; selected AI packages are taken from `llm-agents` when that system provides them.

The main module, [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), imports every directory under `apps/`. Each app module contributes packages, settings, activation, or launch services. On macOS, activation copies app bundles into the Home Manager app directory, routing system-extension bundles and explicitly listed apps to `/Applications`.

The flake's inputs and exact revisions are recorded in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

```mermaid
flowchart TD
  Inputs["Flake inputs"] --> Packages["Platform package set"]
  Packages --> Modules["Home Manager modules"]
  Modules --> Activation["Activation package"]
  Activation --> Desktop["Linux or macOS home"]
  Modules --> Apps["Packages and app configuration"]
```

## Supported Systems

| Target | Platform behavior |
|---|---|
| `x86_64-linux` | Linux Home Manager configuration; host services such as `tailscaled` remain system-managed. |
| `aarch64-darwin` | Apple Silicon macOS configuration, including macOS apps, launchd agents, app placement, and Darwin-only packages. |
| `x86_64-darwin` | Intel macOS configuration; packages absent from the Intel-compatible inputs are omitted or built through the fallback overlay. |

The flake exports `homeConfigurations` for all three target names and a username-only Linux alias. `llm-agents` packages are filtered by platform, so unavailable AI packages are skipped rather than locally reimplemented.
