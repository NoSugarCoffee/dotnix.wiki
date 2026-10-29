## System Design

dotnix is a flake whose `homeConfigurations` select a platform-specific package set and pass it to one Home Manager module. Every directory under `apps/` is imported automatically, so an app module can contribute packages, configuration files, launch agents, or activation actions.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform package set"]
  Packages --> Home["Home Manager configuration"]
  Apps["apps modules"] --> Home
  Home --> Activation["Packages and activation"]
  Activation --> User["User environment"]
```

`nixpkgs` supplies the stable base. `nixpkgs-unstable` supplies selected newer tools through an overlay; `pi.nix` supplies its overlay; `llm-agents.nix` and `nur-packages` provide packages absent from the stable set. Their revisions are pinned in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

The username is a flake output and the single source of truth for configuration names and home paths. The macOS bootstrap makes a temporary copy and rewrites that account for the current machine.

## Supported Systems

The declared targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Platform conditionals select `/home/<user>` on Linux and `/Users/<user>` on macOS, filter packages that are unavailable on a target, and enable macOS-specific app and launch-agent behavior.

On macOS, application bundles are copied into `~/Applications/Home Manager Apps`. Bundles containing system extensions, such as the Tailscale app, are routed to `/Applications` so macOS can activate them. The implementation, including ownership markers and cleanup, is in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
