The flake builds a Home Manager configuration for each supported system. Stable nixpkgs supplies the main package set; unstable nixpkgs supplies selected newer packages, while the Pi and llm-agents inputs provide specialized tools.

The high-level build path is:

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["nixpkgs plus overlays"]
  Packages --> Apps["apps modules"]
  Apps --> Home["home.nix"]
  Home --> Config["Home Manager configuration"]
  Config --> Target["Platform target"]
```

## Flake and overlays

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines the three system targets and creates a package set with:

- stable nixpkgs, configured for unfree packages;
- the Pi overlay;
- local Darwin repacks such as Clash Verge Rev, Pulsar, OBS, JetBrains Air, Ego Lite, Cida, and DigUp;
- selected packages from unstable, including Albert, Cursor, Codex, ChatGPT, and macshot.

The `llm-agents` input is queried per system. Its available packages are filtered by attribute name, so unsupported platforms skip an agent instead of requiring a local fallback derivation.

## Module discovery

[home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports every directory under `apps/`. Adding an app module therefore extends the Home Manager configuration without a central import list. Modules can contribute packages, programs, launchd agents, activation hooks, and configuration files.

On macOS, the activation logic copies app bundles from the Nix environment into `/Applications/Home Manager Apps`. Bundles containing `Contents/Library/SystemExtensions` are routed to `/Applications`, where macOS can activate VPN, camera, or driver extensions. Owned copies are tracked with a bundle sentinel and refreshed by checksum.

## Platform selection

Each Home Manager configuration uses the target system to derive its home directory and available packages. Linux uses `/home/<username>`; Darwin uses `/Users/<username>`. The same module tree is shared, with `lib.meta.availableOn`, Darwin/Linux conditionals, and system-specific package attributes controlling differences.
