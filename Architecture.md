## System Design

dotnix builds one Home Manager configuration per supported system. `flake.nix` pins stable nixpkgs and Home Manager, adds unstable nixpkgs for selected newer packages, and overlays Pi, `llm-agents`, and `nur-packages` sources. The account name is defined once as `username`; bootstrap can rewrite it in a temporary source copy for a new machine.

The configuration selects the system-specific package set, computes the Darwin or Linux home directory, filters AI packages to those available on the target, and imports `home.nix`. That module imports every directory under `apps/`, so an app module is the unit of package and settings ownership.

```mermaid
flowchart LR
  Inputs[Flake inputs] --> Packages[System package set]
  Packages --> Home[Home Manager configuration]
  Apps[apps modules] --> Home
  Home --> Activation[Packages settings and activation]
  Activation --> Environment[User environment]
```

## Supported Systems

| Target | Home directory | Notable behavior |
|---|---|---|
| `x86_64-linux` | `/home/<username>` | Linux packages, user systemd maintenance, host-managed Tailscale daemon |
| `aarch64-darwin` | `/Users/<username>` | Full macOS app set and launchd agents |
| `x86_64-darwin` | `/Users/<username>` | Darwin configuration with packages filtered to Intel support; AI packages unavailable from `llm-agents` are skipped |

On macOS, app bundles are copied out of the Nix store. Bundles with system extensions, and module-listed apps such as 1Password, are routed to `/Applications`; other bundles go to `~/Applications/Home Manager Apps`.
