## Package Providers

Packages that nixpkgs lacks, ships late, or supports only on Linux come from two flake inputs. Their own pins and caches are intentionally not forced to follow dotnix’s nixpkgs revision, because cache hits depend on the provider’s build inputs.

| Source | Used for | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, `paperclip` | Included only when the selected system publishes the package; no Intel macOS set | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | macOS repacks and other missing tools, exposed as `pkgs.nosugarcoffee` | Native package set where available; Intel macOS falls back to an overlay built against nixpkgs 26.05 | `nosugarcoffee.cachix.org` |

The `llmAgentsPackages` list in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) filters names by system availability. Modules use optional attributes such as `pkgs.nosugarcoffee.cua-driver` so unsupported platforms remain evaluable.

Run `just update` to move the locked inputs. New AI agents belong in `llmAgentsPackages`; other missing packages belong in the external `nur-packages` repository rather than a local `package.nix`.
