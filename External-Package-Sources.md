## Package Sources

Stable nixpkgs supplies the normal system packages. Packages missing from nixpkgs, or available only for another platform, come from two flake inputs and are selected through the overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

| Source | Use | Platform and cache behavior |
|---|---|---|
| `llm-agents` | Prebuilt AI-agent packages listed in `llmAgentsPackages`: APM, ccstatusline, Claude Code, Claude Desktop, Grok Bot, Orca, and Paperclip | The module filters names by the selected system; Intel macOS has no packages from this input. Builds are cached by the upstream input’s cache. |
| `nur-packages` | `pkgs.nosugarcoffee` packages, including macOS application repacks and agent-access tooling | Uses published packages where available; Intel macOS uses the overlay against pinned 26.05. The NUR builds are cached at `nosugarcoffee.cachix.org`. |

The inputs intentionally do not follow dotnix’s nixpkgs pin because their binary caches are built against their own package revisions. Updating the lock file is sufficient to consume new package releases; this repository does not add local package definitions.
