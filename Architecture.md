dotnix is assembled as a flake around nixpkgs 26.05 and Home Manager 26.05. The flake creates one Home Manager configuration per supported system and passes the selected package set plus account paths into `home.nix`.

The package set combines stable nixpkgs, an unstable overlay for selected newer tools, the `pi.nix` overlay, NoSugarCoffee's package overlay, and the separately pinned `llm-agents` package set.

This flow shows how a system-specific configuration is assembled:

```mermaid
flowchart LR
  Inputs["flake inputs"] --> Pkgs["system package set"]
  Pkgs --> Home["home.nix"]
  Home --> Apps["apps modules"]
  Apps --> Activation["Home Manager activation"]
  Activation --> Machine["Linux or macOS home"]
```

#### Supported Systems

| System | Configuration | Platform behavior |
|---|---|---|
| x86_64-linux | `<username>-x86_64-linux` | Linux packages and systemd user services |
| aarch64-darwin | `<username>-aarch64-darwin` | macOS apps, launchd agents, and system-extension placement |
| x86_64-darwin | `<username>-x86_64-darwin` | Intel macOS; packages absent from upstream caches may build locally |

`home.nix` imports every directory under `apps/`, so adding an app module adds it to the configuration automatically. macOS app bundles are copied to the Home Manager Apps directory; bundles containing system extensions are routed to `/Applications` so macOS can activate them.
