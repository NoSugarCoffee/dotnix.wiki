## Package Providers

External providers stay separate from the stable nixpkgs/Home Manager pins so their own revisions and binary caches remain compatible.

| Source | Purpose | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix), input `llm-agents` | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | The module filters names to packages shipped for the selected system; no Intel macOS packages. | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages), input `nur-packages` | Packages nixpkgs lacks or ships only for Linux, especially macOS repacks | Exposed as `pkgs.nosugarcoffee`; Intel macOS falls back to its overlay against nixpkgs 26.05 when needed. | `nosugarcoffee.cachix.org` |
| `nixpkgs-unstable` | Newer selected packages such as `macshot`, `code-cursor`, `codex`, and `chatgpt` | Imported per system and overlaid into the main package set. | Nixpkgs substituters |

## Flake Wiring

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) intentionally does not make `llm-agents` or `nur-packages` follow this repository’s nixpkgs. Their packages are built against their own pins, and matching revisions are needed for cache hits.

`extraPackagesOverlay` exposes NUR packages under `pkgs.nosugarcoffee` and selects only packages available on the target platform. Home Manager receives a filtered `llmAgentsPackages` list through `extraSpecialArgs`.

## Updating

Use `just update` or `nix flake update` to update all locked inputs. The scheduled workflow opens a PR for [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock); CI must pass before it merges. When an external provider is appropriate, no package definition is added here.
