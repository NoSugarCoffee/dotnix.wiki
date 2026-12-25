## Package Sources

Packages absent from nixpkgs are not vendored in this repository. [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) combines two external sources:

| Source | Role | Availability and cache |
|---|---|---|
| `llm-agents` | Prebuilt AI-agent packages such as Codex, Claude Code, Pi, APM, Orca, and ccstatusline | Systems published by the input; served primarily by `cache.numtide.com` |
| `nur-packages` | NoSugarCoffee packages and macOS app repacks | Packages are selected per system; served by `nosugarcoffee.cachix.org` |

The `llmAgentsPackages` list filters names against the selected system, so unsupported packages are skipped. Pi is passed separately because its availability differs from the other agents.

The `nur-packages` overlay is exposed as `pkgs.nosugarcoffee`. On x86_64-darwin, where nixpkgs-unstable is unavailable, its overlay builds against the pinned 26.05 set. Modules use availability checks rather than assuming every package exists.

## Binary Caches

[`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) configures trusted keys and substituters for the China mirrors, NixOS, community builds, Pi, Numtide, and NoSugarCoffee. The daemon must trust the user before user-level substituter ordering can affect downloads; the macOS bootstrap configures that prerequisite.
