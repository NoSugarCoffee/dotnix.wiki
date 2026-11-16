## Composition

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) pins nixpkgs 26.05 and Home Manager 26.05, and exposes Home Manager configurations for three systems. The `mkPkgs` function imports nixpkgs with unfree packages enabled, then applies the `extraPackagesOverlay` and the `pi.nix` overlay. Each configuration passes the selected package set, account name, home directory, and available AI-agent packages to [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform package set"]
  Packages --> Home["Home Manager configuration"]
  Home --> Modules["apps modules and home files"]
  Modules --> Activation["Activation package"]
  Activation --> Desktop["User environment"]
```

`llm-agents.nix` supplies prebuilt AI-agent packages when the selected system provides them. `nur-packages` supplies packages missing from nixpkgs, especially macOS application repacks. Intel macOS keeps compatible attributes from the 26.05 package set because nixpkgs-unstable no longer evaluates there.

## Supported Systems

| System | Behavior |
|---|---|
| `x86_64-linux` | Linux Home Manager configuration; system services such as the Nix garbage-collection timer remain host-managed where appropriate |
| `aarch64-darwin` | Apple Silicon macOS configuration, including macOS apps and launchd agents |
| `x86_64-darwin` | Intel macOS configuration; unsupported package attributes are omitted and some newer packages are unavailable |

Platform-specific modules use `lib.mkIf` and package availability checks. macOS application bundles are copied by the activation logic in `home.nix`; bundles containing system extensions are routed to `/Applications`, while ordinary bundles go to `~/Applications/Home Manager Apps`.
