## Package Flow

The flake keeps external package sources separate from the main nixpkgs pin because their binary caches are keyed to their own revisions. The overlay in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes them through `pkgs.nosugarcoffee` and provides a fallback for Intel macOS.

| Source | Contents | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI agent packages such as Codex, Claude Code, Pi, Orca, and Cursor Agent | Missing attributes are skipped; Intel macOS has no llm-agents package set | `cache.numtide.com` |
| [`nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | macOS repacks and packages absent from nixpkgs, including Vicinae, OBS, Clash Verge, and Cida | Prebuilt where supported; Intel macOS uses the overlay against the 26.05 base and builds locally when needed | `nosugarcoffee.cachix.org` |

The `llmAgentsPackages` list in `flake.nix` is filtered against the selected system before being passed to Home Manager. Modules should use `lib.optional` or equivalent checks for `pkgs.nosugarcoffee` attributes rather than defining local derivations.

The user-level Nix configuration lists the China mirrors first on a desktop, followed by Pi, nix-community, Numtide, NoSugarCoffee, and the upstream cache. Bootstrap adds the required system-level cache entries and trusted keys before the first switch. See [`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) and [`AGENTS.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/AGENTS.md).
