## Design

dotnix composes pinned Nix inputs into Home Manager configurations. `flake.nix` defines the username, supported systems, overlays, package sets, and one configuration per platform. `home.nix` imports every directory under `apps/`, so an app module owns its package, settings, launch agents, and activation logic.

The package path is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Platform package overlays"]
  Overlay --> Pkgs["System package set"]
  Pkgs --> Modules["apps modules"]
  Modules --> Home["Home Manager configuration"]
  Home --> Activation["Profile and activation"]
```

`nixpkgs` provides the main package set. `nixpkgs-unstable` supplies selected newer packages through the overlay, `pi` contributes its overlay, `llm-agents` supplies prebuilt AI-agent packages, and `nur-packages` supplies packages missing from nixpkgs or Linux-only packages repacked for supported systems.

## Supported Systems

| Target | Home directory | Behavior |
|---|---|---|
| `x86_64-linux` | `/home/<username>` | Linux configuration; the default Home Manager output also targets this system. |
| `aarch64-darwin` | `/Users/<username>` | Apple Silicon macOS configuration, including app copying, launch agents, and macOS settings. |
| `x86_64-darwin` | `/Users/<username>` | Intel macOS configuration; packages unavailable for Intel are skipped or built through the configured overlay. |

The username is a single value in `flake.nix`; bootstrap rewrites it in a throwaway source copy for the current account. Platform-specific modules use `lib.optional`, `lib.optionals`, and availability checks so unsupported packages are omitted.
