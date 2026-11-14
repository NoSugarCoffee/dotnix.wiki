## System Design

dotnix is a flake that builds Home Manager configurations for three explicit targets. The root output selects a target system, imports the stable nixpkgs pin, applies overlays, and passes the resulting package set plus the selected username and home directory to Home Manager.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Pkgs["System package set"]
  Pkgs --> Modules["home.nix and apps modules"]
  Modules --> Config["Home Manager configuration"]
  Config --> Activation["Packages settings and services"]
  Agents["llm-agents and nur-packages"] --> Pkgs
```

`home.nix` imports every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) automatically. Each app module contributes packages, configuration, activation logic, or launch agents. Shared behavior lives under [`lib/`](https://github.com/NoSugarCoffee/dotnix/tree/main/lib).

#### Supported Systems

The flake evaluates `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. It exposes matching Home Manager configurations, plus a default Linux configuration named from the configured username.

The stable `nixos-26.05` package set is used for every target. `nixpkgs-unstable` is imported only where needed for newer packages. Intel macOS avoids evaluating unstable because that target is not supported there; its modules use the stable package when available and omit unavailable packages. Darwin activation additionally handles macOS application placement and system extensions.

The target username is declared once in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and is rewritten by the macOS bootstrap script in its temporary checkout.
