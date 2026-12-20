## System Design

dotnix composes pinned Nix inputs into Home Manager configurations for one Linux target and two macOS targets. The root flake selects the platform package set, adds external overlays, and passes system-specific agent packages into the shared [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) module. That module imports every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), so each app module contributes its packages and settings declaratively.

The main dependency and configuration flow is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Platform["Platform package set"]
  Agents["llm-agents packages"] --> Overlay["Extra package overlay"]
  NUR["nur-packages overlay"] --> Overlay
  Unstable["nixpkgs unstable"] --> Overlay
  Platform --> Overlay
  Overlay --> Home["Home Manager configuration"]
  Home --> Apps["apps modules"]
  Apps --> Profile["User profile and activation"]
```

The flake pins `nixpkgs` and Home Manager to the 26.05 release line. Darwin uses `nixpkgs-darwin`; Linux uses `nixpkgs`. `nixpkgs-unstable` supplies selected newer packages such as `code-cursor` and `macshot` where supported. The external package sets remain on their own pins so their binary caches match the package revisions.

#### Supported Systems

- `x86_64-linux`: the default configuration and Linux-specific packages such as CopyQ.
- `aarch64-darwin`: Apple Silicon macOS, including the available AI-agent and macOS application packages.
- `x86_64-darwin`: Intel macOS; packages from `nur-packages` can build against the 26.05 package set because current nixpkgs unstable no longer evaluates for this target. `llm-agents` packages are omitted when that input has no package for the system.

All configurations expose the same Home Manager entry point, while package availability and app activation are selected by the target system.
