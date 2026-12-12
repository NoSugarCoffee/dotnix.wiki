## System Design

dotnix combines stable nixpkgs, a Darwin-specific nixpkgs branch, unstable packages for selected tools, Home Manager, and two external package sets. `home.nix` imports every directory under `apps/`, so an app module owns its packages and related configuration.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Overlay["Platform overlay"]
  Overlay --> Packages["Home packages"]
  Packages --> Apps["apps modules"]
  Apps --> Home["Home Manager"]
  Home --> Activation["Activation and services"]
  Home --> Config["User configuration"]
```

`flake.nix` constructs a package set per target system. The stable or Darwin branch is selected by platform; the unstable set supplies packages such as `macshot` and current `code-cursor`/`codex` where appropriate. `llm-agents` packages are selected only when that system publishes them, while `nur-packages` is exposed as `pkgs.nosugarcoffee` and filtered to packages available on the host.

Home Manager receives the selected packages plus the account name and home directory, then evaluates `home.nix`. The resulting configuration includes shared shell and settings, platform-specific services, app placement on macOS, and activation for agent settings, Pi extensions, runtime setup, and garbage collection.

## Supported Systems

| System | Configuration behavior |
|---|---|
| `x86_64-linux` | Uses stable nixpkgs; Linux-only service behavior is available, including the user Nix GC timer. |
| `aarch64-darwin` | Uses `nixpkgs-darwin`; receives Darwin applications and packages published for Apple Silicon. |
| `x86_64-darwin` | Uses `nixpkgs-darwin`; skips packages without Intel builds and evaluates the external overlay against the stable pin where needed. |

The AI-agent input does not publish all packages for Intel macOS, so those modules are omitted there rather than replaced with local derivations.
