## System Design

dotnix evaluates one Home Manager configuration for each supported system. `flake.nix` selects `nixpkgs-26.05-darwin` for macOS and `nixpkgs-26.05` for Linux, then applies overlays for Pi and additional package sets. `home.nix` imports every directory under `apps/`, so an app module carries its own packages, configuration, and activation behavior.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform package set"]
  Packages --> Overlay["Pi and external overlays"]
  Overlay --> Home["Home Manager configuration"]
  Home --> Activation["Packages links and activation"]
  Activation --> Desktop["User environment"]
```

`llm-agents.nix` supplies prebuilt AI-agent packages where available. `nur-packages` supplies packages absent from nixpkgs, especially repacked macOS applications. The overlay filters packages by host platform; Intel macOS retains compatible 26.05 attributes when upstream inputs do not provide builds.

The username is exposed as the `username` flake output. Home configurations are emitted for Linux, Apple Silicon macOS, and Intel macOS, with home directories derived from the selected system.

## Supported Systems

| Target | Package base | Notable behavior |
|---|---|---|
| `x86_64-linux` | `nixpkgs` 26.05 | Linux-only utilities and systemd user services are available. |
| `aarch64-darwin` | `nixpkgs-26.05-darwin` | Full macOS application set and launchd agents. |
| `x86_64-darwin` | `nixpkgs-26.05-darwin` | Intel-compatible attributes; packages unavailable for Intel are omitted. |

Source: [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
