## Package Inputs

The flake keeps packages outside stable nixpkgs in two inputs, each using its own package set and cache:

| Source | Purpose | Selection | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI-agent packages such as APM, Claude Code, Claude Desktop, Orca, Paperclip, and ccstatusline | Names in `llmAgentsPackages` are included only when published for the target system. | `cache.numtide.com` |
| [`nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for Linux, including macOS application repacks | Available packages are exposed as `pkgs.nosugarcoffee.<name>` and guarded with `lib.optional`. | `nosugarcoffee.cachix.org` |

Neither input follows this flake’s nixpkgs revision: their prebuilt artifacts require their own pinned revisions for cache hits. `nur-packages` publishes Apple Silicon and Linux builds; its overlay supplies compatible Intel macOS packages against the project’s 26.05 nixpkgs where possible. The `llm-agents` input does not provide Intel macOS builds, so those names are omitted there.

## Updating

A normal `nix flake update` refreshes both inputs. The repository’s scheduled update workflow opens a PR and relies on CI before squash auto-merge.
