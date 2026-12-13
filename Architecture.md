## Overview

dotnix evaluates one Home Manager configuration for each supported system. The flake selects the platform package set, overlays external packages, and passes the resulting package set plus agent packages into the shared [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) module.

The evaluation flow is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["Platform package set"]
  Packages --> Overlay["External package overlays"]
  Overlay --> Home["Home Manager modules"]
  Home --> Target["Linux or macOS activation"]
```

## Inputs and evaluation

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) pins stable Linux nixpkgs, a Darwin-specific nixpkgs branch, nixpkgs-unstable, Home Manager release 26.05, `llm-agents`, and `nur-packages`. [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock) records the exact revisions used by builds.

For each target, `mkPkgs` selects `nixpkgs-darwin` on macOS and `nixpkgs` on Linux, enables unfree packages, and applies an overlay. The overlay exposes NoSugarCoffee packages under `pkgs.nosugarcoffee`, uses unstable packages where stable is behind, and supplies the `codex` package from `llm-agents` when available.

The configuration passes `llmAgentsPackages`, the optional Pi package, the account name, and the platform-specific home directory to Home Manager. The same module is therefore reused by the Linux and both Darwin configurations.

## Supported Systems

The flake exposes these targets:

| System | Home directory | Platform behavior |
| --- | --- | --- |
| `x86_64-linux` | `/home/<user>` | Uses stable nixpkgs; host services such as `tailscaled` remain system-managed. |
| `aarch64-darwin` | `/Users/<user>` | Uses the Darwin branch and macOS app/launchd behavior. |
| `x86_64-darwin` | `/Users/<user>` | Uses the Darwin branch; unstable evaluation is avoided where it is unsupported. |

`llm-agents` packages are filtered by system availability. Pi is omitted on Intel macOS when that input provides no package, while app modules similarly omit packages unavailable for the selected platform. macOS activation copies application bundles and routes bundles containing system extensions to `/Applications`; other bundles use the Home Manager applications directory. These behaviors are implemented in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
