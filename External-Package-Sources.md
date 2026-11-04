## Package sources outside nixpkgs

The flake uses two external sources for packages that nixpkgs lacks or does not support on the required platform.

| Source | Contents | Platform behavior | Cache |
|---|---|---|---|
| [llm-agents.nix](https://github.com/numtide/llm-agents.nix) | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | Names are selected only when the input publishes them for the target system; Intel macOS has no packages from this input. | `cache.numtide.com` |
| [NoSugarCoffee/nur-packages](https://github.com/NoSugarCoffee/nur-packages) | Apps and tools such as Cida, Clash Verge, OBS repacks, Pulsar, and CuaDriver | Uses published packages where available; the overlay filters by host platform and builds Intel macOS packages against nixpkgs 26.05 when necessary. | `nosugarcoffee.cachix.org` |

The package set is exposed as `pkgs.nosugarcoffee`. Modules use optional attribute checks, so unsupported packages are skipped rather than replacing the platform's package set with a local derivation.

The lock file pins the exact revisions. Run `just update` or `nix flake update` to advance them; the automated flake-update workflow opens a PR for review and CI.
