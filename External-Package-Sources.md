Packages absent from the stable nixpkgs release are supplied by dedicated flake inputs rather than local package definitions.

| Source | Used for | Platform behavior | Cache |
| --- | --- | --- | --- |
| [llm-agents.nix](https://github.com/numtide/llm-agents.nix) | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | Packages are selected only when the input exports them for the target system; x86_64-darwin has no llm-agents packages | `cache.numtide.com` |
| [nur-packages](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for Linux, especially macOS application repacks | Exposed under `pkgs.nosugarcoffee`; x86_64-darwin uses the overlay against dotnix’s nixpkgs 26.05 when a native package set is unavailable | `nosugarcoffee.cachix.org` |

These inputs intentionally keep their own nixpkgs pins. Matching their locked revisions is required for their prebuilt binaries to substitute from the corresponding cache. The current [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock) records the exact revisions and hashes used by the configuration.

The stable flake package set also overlays selected packages from nixpkgs-unstable, including `macshot`, `code-cursor`, `codex`, and `chatgpt`, because the stable release can lag upstream or omit a target platform.
