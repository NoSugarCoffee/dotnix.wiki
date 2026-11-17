## Package Sources

Packages unavailable in the selected nixpkgs revision come from two flake inputs:

| Source | Role | Cache and platform notes |
|---|---|---|
| `llm-agents` | AI agents such as Claude Code, Pi companions, and other agent tools | `cache.numtide.com`; only packages exposed for the host system are selected. |
| `nur-packages` | Repacked macOS applications and other packages nixpkgs lacks | `nosugarcoffee.cachix.org`; Intel macOS falls back to an overlay built against the 26.05 package set. |

The names used from `llm-agents` are listed in `llmAgentsPackages` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Missing attributes are filtered out instead of being replaced with local derivations. `nur-packages` is exposed under `pkgs.nosugarcoffee` and modules use optional attributes for platform gaps.

The selected package base is `nixpkgs-26.05-darwin` on macOS and `nixpkgs-26.05` on Linux. `nixpkgs-unstable` is imported only where needed for newer tools such as macshot, Cursor, and Codex on non-Intel systems.

## Binary Caches

The managed Nix settings prefer the TUNA and USTC mirrors, then Pi, nix-community, Numtide, NoSugarCoffee, and the upstream Nix cache. The daemon must trust the user for user-level substituter ordering to take effect. macOS bootstrap adds the required trusted-user and system cache settings before the first full switch.

Source: [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [apps/nix/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix).
