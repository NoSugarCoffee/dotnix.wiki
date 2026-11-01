## System Design

dotnix combines pinned Nix inputs with Home Manager modules. `flake.nix` selects the target system, creates the matching package set and overlay, then passes the account and platform paths into `home.nix`. Home Manager imports every directory under `apps/`, so each application module owns its packages and related configuration.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Flake["flake.nix"]
  Flake --> Overlay["Package overlays"]
  Flake --> HM["Home Manager configuration"]
  Overlay --> HM
  HM --> Apps["apps modules"]
  Apps --> Home["User environment"]
```

The overlay combines stable `nixpkgs`, selected packages from `nixpkgs-unstable`, the `pi.nix` overlay, and the `nur-packages` namespace. AI-agent packages are selected from `llm-agents` only when that system provides them.

Sources: [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix)

## Supported Systems

| Target | Home directory | Notable behavior |
|---|---|---|
| `x86_64-linux` | `/home/<user>` | Linux packages and host-managed services such as `tailscaled` |
| `aarch64-darwin` | `/Users/<user>` | macOS apps, launch agents, system-folder routing, and full supported package set |
| `x86_64-darwin` | `/Users/<user>` | Intel macOS; packages unavailable for Intel are skipped or built through the overlay |

The flake exposes a default Linux configuration plus explicit configurations named by username and system.
