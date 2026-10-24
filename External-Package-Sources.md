## Package Sources

The configuration uses nixpkgs for ordinary packages and overlays two sources for packages that are missing from the stable release or are distributed as prebuilt application binaries. The source wiring lives in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); exact revisions are pinned in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

| Source | Used for | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | The flake filters the list by attributes available for the selected system; Intel macOS has no packages from this source. | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | macOS repacks and other packages nixpkgs lacks or ships only for Linux | Exposed as `pkgs.nosugarcoffee`; prebuilt for the systems it supports. On `x86_64-darwin`, the overlay builds supported packages against the pinned 26.05 set. | `nosugarcoffee.cachix.org` |

The `llm-agents` package list is declared in `llmAgentsPackages` and uses only names present for the target system. This keeps platform gaps explicit without adding local derivations. The NUR overlay is installed under its own namespace so modules can use optional attributes without replacing nixpkgs packages.

## Updating Inputs

Run `just update` or `nix flake update` to refresh the lock file. The automated flake-update workflow opens a pull request; CI must pass before the update is merged. Package availability and cache behavior follow the revisions recorded in the lock file.
