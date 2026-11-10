## Package sources outside stable nixpkgs

The flake keeps package definitions out of this repository. Modules consume either the normal nixpkgs package set or one of two external inputs, selected in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

| Source | Used for | Systems and delivery |
| --- | --- | --- |
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI-agent packages such as `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | Available package attributes are filtered per system; the configured targets use Linux and Apple Silicon builds. No Intel macOS packages are supplied. Built artifacts are cached on `cache.numtide.com`. |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for Linux, especially macOS application repacks | Uses `packages.${system}` where published. On Intel macOS, its overlay is filtered against stable 26.05 because unstable nixpkgs dropped that target. Apple Silicon and Linux builds are served from `nosugarcoffee.cachix.org`; Intel Mac packages build locally. |

The `llmAgentsPackages` list in the flake checks both whether a system has an `llm-agents` package set and whether each requested name exists, so unsupported packages are skipped instead of being vendored here. NUR packages are exposed under `pkgs.nosugarcoffee` and app modules use optional checks for packages unavailable on a selected system.

Both inputs are ordinary flake inputs. Updating their pins is handled by [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock) and `nix flake update`; no package derivation is added to dotnix.
