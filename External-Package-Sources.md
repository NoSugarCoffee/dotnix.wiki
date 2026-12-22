## Package Sources

| Source | Role | Platform notes |
|---|---|---|
| `llm-agents` | Prebuilt AI agents listed in `llmAgentsPackages`; `pi` is passed separately. | Attributes are filtered by selected system; Intel macOS has no llm-agents packages. |
| `nur-packages` | `pkgs.nosugarcoffee` for packages nixpkgs lacks or ships only for Linux, especially macOS repacks. | Published packages are used where available; Intel macOS evaluates the overlay against pinned 26.05. |
| nixpkgs-unstable | Selected newer tools such as `macshot` and `code-cursor`. | Not evaluated on Intel macOS where the unstable set cannot evaluate. |

The inputs intentionally do not follow dotnix’s nixpkgs pins: their own pins must match their binary caches. Relevant caches include `cache.numtide.com` for llm-agents and `nosugarcoffee.cachix.org` for NoSugarCoffee packages. The Nix module also configures Pi, nix-community, and NixOS caches.

The source wiring is defined in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), while cache order and trusted keys are managed by [apps/nix/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix).
