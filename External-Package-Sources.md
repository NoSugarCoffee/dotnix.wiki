## Package Providers

Packages are selected in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and consumed by app modules through normal `pkgs` attributes or explicit package arguments.

| Source | Purpose | Platform behavior | Cache |
|---|---|---|---|
| `llm-agents` | Prebuilt AI-agent packages such as Claude Code, Pi, APM, ccstatusline, and Orca | Ships Linux and Apple Silicon packages; missing attributes are filtered out, including Intel macOS gaps | `cache.numtide.com` |
| `nur-packages` | NoSugarCoffee packages absent from nixpkgs, especially macOS app repacks | Uses published packages where available; Intel macOS falls back to its overlay against nixpkgs 26.05 | `nosugarcoffee.cachix.org` |
| `nixpkgs-unstable` | Selected newer tools such as macshot, Cursor, and Codex | Imported only where evaluation is supported; Intel macOS retains stable attributes | Nix substituters |

The flake deliberately does not vendor package derivations for these inputs. Update the lock file with `just update` or `nix flake update`; package availability follows the pinned input revisions.

The Nix module configures trusted substituters for NixOS, Numtide, NoSugarCoffee, Pi, and community caches. macOS bootstrap additionally configures regional mirrors and can route uncached daemon downloads through Clash.
