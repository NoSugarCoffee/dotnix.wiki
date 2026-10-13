## Flake and module flow

The flake pins the stable nixpkgs and Home Manager release branches, imports unstable selectively for newer packages, and adds `pi.nix` and `llm-agents.nix`. `home.nix` discovers every directory below `apps/` and imports it as a Home Manager module. Local derivations are exposed by the overlay in `flake.nix`.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Pkgs["System package set"]
  Pkgs --> Overlay["Local package overlay"]
  Overlay --> Home["Home Manager configuration"]
  Apps["apps modules"] --> Home
  Home --> Activation["Packages files launch agents"]
  Activation --> Desktop["Linux or macOS home"]
```

The configuration constructs one Home Manager target per supported system, with a Linux home directory under `/home` and macOS homes under `/Users`. The `llm-agents` package list is filtered by system availability; missing packages are skipped instead of rebuilt locally.

Source: [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

## Supported Systems

| System | Configuration | Notable behavior |
|---|---|---|
| x86_64 Linux | `<username>-x86_64-linux` and the default `<username>` target | Linux packages and shell tooling; macOS-only applications are filtered out. |
| aarch64 macOS | `<username>-aarch64-darwin` | Apple Silicon desktop apps, launchd agents, copied application bundles, and Colima. |
| x86_64 macOS | `<username>-x86_64-darwin` | Intel-compatible macOS package variants where pins provide them. |

The Home Manager modules use `lib.meta.availableOn` or explicit Darwin checks for platform-limited packages. The overlay selects architecture-specific release assets through each package’s `pin.json`; `llm-agents.nix` contributes only attributes available for the selected system.

Source: [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps).
