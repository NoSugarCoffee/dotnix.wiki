## System Design

The flake imports stable nixpkgs 26.05, nixpkgs-unstable, Home Manager, `pi.nix`, `llm-agents.nix`, and `nur-packages`. `mkPkgs` imports nixpkgs with unfree software enabled and applies the local overlay plus the Pi overlay. The Home Manager configuration imports every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), so an app module is added by creating a directory.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Package overlays"]
  Overlay --> Pkgs["System package set"]
  Pkgs --> Home["Home Manager configuration"]
  Apps["apps modules"] --> Home
  Home --> Activation["Packages, links, launch agents, activation"]
  System["Linux or macOS target"] --> Home
```

`mkHomeConfiguration` derives the home directory from the target system, passes the username and platform package set to `home.nix`, and exposes one configuration for each supported system. The `username` output is also used by bootstrap and CI.

## Supported Systems

| System | Behavior |
|---|---|
| `x86_64-linux` | Linux Home Manager configuration and Linux-compatible packages; host services such as `tailscaled` remain outside this repository. |
| `aarch64-darwin` | Apple Silicon macOS configuration, including copied application bundles, launchd integration, and macOS-only apps. |
| `x86_64-darwin` | Intel macOS configuration; packages unavailable on Intel are skipped or built through the compatible overlay path. |

`llm-agents.nix` packages are selected only when that input publishes the requested system. The flake avoids evaluating nixpkgs-unstable on Intel macOS and uses the stable package set there when necessary.

On macOS, Home Manager copies app bundles into `~/Applications/Home Manager Apps`. Bundles with system extensions, and modules explicitly requiring the system folder, are routed to `/Applications` with ownership sentinels.
