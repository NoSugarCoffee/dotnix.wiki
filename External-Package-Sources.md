## Sources

Packages missing from nixpkgs are supplied by two flake inputs rather than local derivations.

| Source | Role | Platform behavior | Cache |
|---|---|---|---|
| [llm-agents.nix](https://github.com/numtide/llm-agents.nix) | AI-agent packages such as Antigravity CLI, APM, ccstatusline, Claude Code, Claude Desktop, Grok Bot, Orca, and Pi | The module selects only attributes shipped for the target; there are no Intel macOS builds for the current agent set. | `cache.numtide.com` |
| [NoSugarCoffee/nur-packages](https://github.com/NoSugarCoffee/nur-packages) | Other missing packages and macOS app repacks | Prebuilt for supported systems; Intel macOS uses its overlay against the pinned 26.05 package set and builds locally when necessary. | `nosugarcoffee.cachix.org` |

The `llmAgentsPackages` list and `piPackage` selection live in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). The NUR overlay is exposed as `pkgs.nosugarcoffee` and consumed conditionally by app modules.

## Updating

Update the inputs with `nix flake update` or `just update`. The automated workflow opens a daily update pull request; CI must pass before its squash merge. No package definition is added to this repository for these sources.
