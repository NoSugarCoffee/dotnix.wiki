## Package Sources

Packages come from the pinned inputs declared in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). The lock revisions below are recorded in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

| Source | Used for | Platform and cache behavior |
|---|---|---|
| `nixpkgs` / `nixpkgs-darwin` | Stable base packages | Linux uses `nixpkgs`; macOS uses the Darwin branch |
| `nixpkgs-unstable` | Selected newer packages such as macshot, code-cursor, and codex | Imported only where the target supports its evaluation |
| `llm-agents` | Prebuilt AI-agent packages listed by `llmAgentsPackages` | Packages are filtered by system; its cache is `cache.numtide.com` |
| `nur-packages` | NoSugarCoffee packages and macOS application repacks | Uses `pkgs.nosugarcoffee`; builds are served from `nosugarcoffee.cachix.org` where available |

The current lock pins include llm-agents `6a857f7c6d24` and nur-packages `97e952cb49e2`. Neither external input is made to follow dotnix's main nixpkgs revision: their own pins and caches are part of the reproducible build path.

On Intel macOS, nixpkgs-unstable and its package set are not evaluated. The NoSugarCoffee overlay instead filters packages against the stable platform, allowing supported packages to build locally while unavailable ones are omitted.
