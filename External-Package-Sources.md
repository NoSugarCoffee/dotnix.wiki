## Package Providers

Packages are selected in `flake.nix` and exposed to app modules through the package set. The repository does not define local package derivations for software already provided by these inputs.

| Source | Role | Cache and platform behavior |
|---|---|---|
| `nixpkgs` 26.05 | Stable base for Linux and shared packages | `cache.nixos.org`; Linux uses the stable channel |
| `nixpkgs-darwin` 26.05 | Darwin base package set | Darwin-specific binaries are selected through the overlay |
| `nixpkgs-unstable` | Selected newer packages such as `macshot`, Cursor, and Codex on supported Darwin systems | Intel Darwin avoids evaluating this input |
| `numtide/llm-agents.nix` | Prebuilt AI-agent packages | `cache.numtide.com`; packages are filtered by system |
| `NoSugarCoffee/nur-packages` | Packages nixpkgs lacks or ships only for Linux, including macOS repacks | `nosugarcoffee.cachix.org`; Intel Darwin may build against the 26.05 overlay |

### AI-Agent Packages

The `llmAgentsPackages` list in `flake.nix` names the AI packages consumed by the configuration: `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip`. Missing attributes are skipped on systems where the upstream flake does not publish them.

### NoSugarCoffee Packages

The `nosugarcoffee` overlay is used for packages such as app repacks and tools absent from the stable channel. The module checks package availability before adding optional attributes, so a platform gap does not make evaluation fail. The upstream package set is updated independently and its binaries are served from the Cachix cache when available.

### Substituter Order

Home Manager configures TUNA and USTC mirrors first, followed by the Pi, nix-community, Numtide, NoSugarCoffee, and NixOS caches. The macOS bootstrap adds the China mirrors and NoSugarCoffee cache at daemon level before the first switch. The daemon must trust the configured user for user-level substituter ordering to take effect.
