## System Design

dotnix is a flake-backed Home Manager configuration. The account name is defined once in `flake.nix`; each output combines that account with one of three supported systems and imports the modules under `apps/` through `home.nix`.

The flake keeps separate package sources for different needs: the stable 26.05 channel for the main configuration, the 26.05 Darwin channel for macOS binaries, unstable nixpkgs for selected newer tools, `pi.nix` for Pi integration, `llm-agents.nix` for prebuilt AI-agent packages, and `nur-packages` for packages maintained outside nixpkgs. The lockfile pins all inputs.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Overlay["Platform overlays"]
  Overlay --> Packages["System package set"]
  Packages --> Modules["Home Manager modules"]
  Modules --> Activation["Activation and user environment"]
  Account["Single username"] --> Config["System configuration"]
  Config --> Modules
```

`extraPackagesOverlay` adds the NoSugarCoffee package namespace and selected unstable packages, while `mkPkgs` selects the Darwin or Linux base channel and applies the Pi overlay. The Intel Darwin path avoids evaluating unstable nixpkgs and uses the supported stable attributes instead.

## Configuration Flow

`mkHomeConfiguration` passes the selected package set and system to Home Manager. The resulting configuration includes shared packages and settings, platform-specific modules, shell environment, scheduled maintenance, and macOS application placement. `home.nix` discovers every `apps/*` module, so adding an app module extends the generated home environment without editing a central import list.

The macOS activation phase copies application bundles out of the Nix store. Bundles containing system extensions, and explicitly designated system-folder apps, are placed in `/Applications`; other bundles go to `~/Applications/Home Manager Apps`. Ownership markers make later cleanup safe.

#### Supported Systems

The flake exposes `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Linux uses the stable nixpkgs package set and host-managed services where required. Apple Silicon uses the Darwin channel and can consume the published NoSugarCoffee and AI-agent caches. Intel macOS retains stable attributes where unstable evaluation is unsupported; packages unavailable for that platform are omitted or built locally when the overlay provides them.
