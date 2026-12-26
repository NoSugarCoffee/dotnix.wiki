The flake selects one of three systems, imports the matching nixpkgs branch, applies overlays for external packages, and builds a Home Manager configuration for the account declared by `username`.

## Configuration flow

```mermaid
flowchart LR
  Inputs["flake inputs"] --> Packages["nixpkgs and overlays"]
  Packages --> Modules["home.nix and apps modules"]
  Modules --> Config["Home Manager configuration"]
  Config --> Activation["switch, build, or CI"]
```

`nixpkgs-darwin` is used on macOS and `nixpkgs` on Linux. The overlay adds the NoSugarCoffee package namespace, selected unstable packages, and a cached `codex` fallback. `llm-agents` supplies AI-agent packages from its own pinned package set; `nur-packages` supplies packages nixpkgs lacks or ships only for Linux.

`home.nix` imports every directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), so each app module can contribute packages, files, activation, launchd, or systemd configuration. The account and home directory are passed as special arguments, while system-specific package gaps are skipped during evaluation.

## Supported Systems

- `x86_64-linux`: the default Linux Home Manager configuration.
- `aarch64-darwin`: Apple Silicon macOS, including the broadest set of cached agent and desktop packages.
- `x86_64-darwin`: Intel macOS, using the Darwin 26.05 package set and local overlay builds where necessary; packages unavailable on Intel are omitted.

macOS activation copies ordinary application bundles to `~/Applications/Home Manager Apps`. Bundles containing `Contents/Library/SystemExtensions` go to `/Applications` so macOS can activate network, camera, or driver extensions.
