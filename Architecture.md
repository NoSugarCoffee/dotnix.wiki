## Overview

dotnix builds Home Manager configurations from a pinned flake for Linux and macOS. The flake combines the stable `nixpkgs` and Home Manager 26.05 inputs with `nixpkgs-unstable` for selected newer tools, `pi.nix` for Pi integration, `llm-agents.nix` for prebuilt AI-agent packages, and the NoSugarCoffee package overlay for packages missing from nixpkgs.

The selected system is passed through `mkPkgs`, which enables unfree packages and applies the external overlays. Each system then receives a Home Manager configuration importing every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps). The lock file records exact revisions and hashes for these inputs, so updates are explicit and reproducible.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["System packages and overlays"]
  Packages --> Home["Home Manager configuration"]
  Home --> Target["Linux or macOS user environment"]
```

See [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock), and [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

## Supported Systems

The flake exposes these targets:

| Target | Home path | Platform behavior |
|---|---|---|
| `x86_64-linux` | `/home/<user>` | Linux Home Manager configuration; Linux-only services and packages are available. |
| `aarch64-darwin` | `/Users/<user>` | Apple Silicon macOS configuration, including macOS apps and launchd agents. |
| `x86_64-darwin` | `/Users/<user>` | Intel macOS configuration; packages unavailable for Intel are filtered or built through the package overlay when supported. |

`mkHomeConfiguration` creates named outputs such as `<username>-x86_64-linux`, `<username>-aarch64-darwin`, and `<username>-x86_64-darwin`. The `username` value is declared once in `flake.nix`; the macOS bootstrap can rewrite it in a temporary copy for the current account.
