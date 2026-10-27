## Flake and Home Manager design

The flake pins stable nixpkgs and Home Manager to 26.05, adds unstable nixpkgs for selected newer packages, and exposes one Home Manager configuration for each supported system. `home.nix` imports every directory under `apps/`, so an app module can provide packages, configuration, activation, or launch agents.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Package overlays"]
  Overlay --> Pkgs["System package set"]
  Pkgs --> Modules["apps modules"]
  Modules --> Home["Home Manager configuration"]
  Home --> Activation["Build or switch"]
```

`flake.nix` derives the account name, home directory, and target system together. `justfile` constructs a target from `$USER` plus the host architecture and OS; the macOS bootstrap can inject the current account into a temporary source copy without changing the checkout.

External packages are namespaced instead of vendored here: `llm-agents` supplies prebuilt AI tools where available, while `nur-packages` supplies the project’s other missing packages and macOS repacks. Their own pins and caches are intentionally independent of this flake’s nixpkgs pin.

## Supported Systems

| Target | Configuration | Platform behavior |
|---|---|---|
| `x86_64-linux` | `<username>-x86_64-linux` | Linux packages and services; Tailscale’s daemon remains host-managed. |
| `aarch64-darwin` | `<username>-aarch64-darwin` | Apple Silicon apps, launchd jobs, app copying, and system-extension placement. |
| `x86_64-darwin` | `<username>-x86_64-darwin` | Intel macOS; packages unavailable for Intel are skipped or built through the NUR overlay. |

The [flake outputs](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) filter optional packages by platform. macOS app bundles with system extensions are copied to `/Applications`; other Home Manager apps go to `~/Applications/Home Manager Apps`.
