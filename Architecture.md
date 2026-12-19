## Flake and Home Manager design

The flake pins stable nixpkgs 26.05, a Darwin-specific 26.05 branch, nixpkgs-unstable for selected packages, Home Manager, `llm-agents`, and `nur-packages`. `mkPkgs` selects the Darwin or Linux package set and applies an overlay; `mkHomeConfiguration` supplies the account and platform paths to the shared Home Manager module.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Platform package overlay"]
  Overlay --> Config["Home Manager configuration"]
  Config --> Modules["apps modules"]
  Modules --> Home["User home and services"]
  Config --> CI["Build and activation checks"]
```

`home.nix` imports every directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), so an app module carries its package, configuration, activation, and launch-service behavior. Shared helpers live under [lib/](https://github.com/NoSugarCoffee/dotnix/tree/main/lib).

The `llm-agents` package list is filtered by system availability; `pi` is passed separately because Intel macOS has no upstream package. Pull-request builds expose `pullRequestHomeConfigurations` with CI stand-ins for large vendor packages.

## Supported Systems

| Target | Behavior |
|---|---|
| `x86_64-linux` | Stable nixpkgs packages, Linux services, and Linux-supported agent packages. |
| `aarch64-darwin` | Darwin package set, macOS app placement, launchd agents, and available AI-agent packages. |
| `x86_64-darwin` | Darwin package set without unstable evaluation; unsupported overlay packages are omitted or built locally against 26.05. |

On macOS, bundles containing system extensions are copied to `/Applications`; other Home Manager apps use `~/Applications/Home Manager Apps`. The routing and ownership logic is in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
