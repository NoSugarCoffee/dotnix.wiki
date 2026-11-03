## Package Sources

Packages missing from stable nixpkgs are sourced through two flake inputs declared in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix):

| Source | Role | Platform notes | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | Prebuilt AI agents listed in `llmAgentsPackages`: APM, ccstatusline, Claude Code/Desktop, Grok Bot, Orca, and Paperclip | Packages are selected only when the input publishes the target system; no Intel macOS packages are expected. | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | NUR packages and macOS repacks exposed as `pkgs.nosugarcoffee` | Prebuilt for supported systems; Intel macOS evaluates the overlay against stable 26.05 and builds locally. | `nosugarcoffee.cachix.org` |

Neither source is vendored in this repository. Update their revisions with `nix flake update` or `just update`; the package modules guard missing attributes with platform-aware conditionals.
