## Package Providers

Packages missing from the pinned nixpkgs release are supplied by two flake inputs:

| Source | Purpose | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | Prebuilt AI-agent packages such as APM, Claude Code, Claude Desktop, ccstatusline, Grok Bot, Orca, and Paperclip | `flake.nix` adds only package names available for the selected system; Intel macOS gaps are skipped | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Missing or Linux-only nixpkgs packages, especially macOS application repacks | Published packages are used where available; the Intel-macOS overlay builds against nixpkgs 26.05 | `nosugarcoffee.cachix.org` |

The NUR set is exposed as `pkgs.nosugarcoffee`. The AI list is defined by `llmAgentsPackages` in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). These inputs remain on their own pins so their binary caches match their builds.
