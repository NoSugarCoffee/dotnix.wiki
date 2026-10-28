## System Design

The flake pins stable nixpkgs and Home Manager to 26.05, adds an unstable nixpkgs view for selected newer packages, and composes Home Manager modules from every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps). The account name is defined once in `flake.nix`; bootstrap can rewrite it in a temporary source copy for a new machine.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform package set"]
  Packages --> Modules["Home Manager apps modules"]
  Modules --> Config["Home configuration"]
  Config --> Activation["Activation package"]
  Activation --> User["User environment"]
  Agents["llm-agents and nur-packages"] --> Packages
```

`extraPackagesOverlay` exposes the NoSugarCoffee package namespace and selected unstable packages. `pi.nix` adds its overlay. `llm-agents.nix` contributes only the agent packages available for the selected system, so unsupported Intel-macOS packages are skipped instead of rebuilt locally.

## Supported Systems

| Target | Behavior |
|---|---|
| `x86_64-linux` | Linux Home Manager configuration; host services such as `tailscaled` remain outside this repository. |
| `aarch64-darwin` | Apple Silicon macOS configuration with macOS applications, launchd agents, app copying, and system-extension placement. |
| `x86_64-darwin` | Intel macOS configuration; packages unavailable for Intel are filtered or built through the NUR overlay against the stable pin. |

[`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports all app modules automatically. On macOS, application bundles requiring system extensions are copied to `/Applications`; other bundles go to `~/Applications/Home Manager Apps`.
