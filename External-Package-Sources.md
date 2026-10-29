## Package Sources

Packages unavailable in stable nixpkgs come from two flake inputs. They remain separate from the main nixpkgs pin because their binary caches are built against their own revisions.

| Source | Use | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI agent packages such as APM, Claude Code, Claude Desktop, ccstatusline, Grok Bot, Orca, and Paperclip | Packages are included only when the selected system provides them; Intel macOS has no set | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for Linux, including macOS app repacks | Uses prebuilt packages on supported systems; Intel macOS builds through its overlay against nixpkgs 26.05 | `nosugarcoffee.cachix.org` |

`flake.nix` builds `llmAgentsPackages` by filtering names present for the target. The NUR overlay is exposed under `pkgs.nosugarcoffee`; modules use optional attributes so unsupported packages are skipped. Update the lock file with `nix flake update` rather than adding local package definitions.

The lock graph in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock) pins both inputs and their transitive dependencies.
