## Overview

Packages absent from stable nixpkgs are supplied by flake inputs and exposed through the package overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Modules consume them conditionally, so a package is installed only on systems for which its source provides a build.

| Source | Purpose | Selection and platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | Prebuilt AI-agent packages such as `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip`. | `flake.nix` collects names from `llm-agents.packages.<system>`; missing attributes are skipped. The source does not provide Intel macOS packages. | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for another platform, including repacked macOS applications. | Exposed as `pkgs.nosugarcoffee`. Supported systems use the upstream package set; Intel macOS uses the overlay against stable 26.05 and filters packages by platform availability. | `nosugarcoffee.cachix.org` |
| [`nixpkgs-unstable`](https://github.com/NixOS/nixpkgs/tree/nixpkgs-unstable) | A small set of newer packages such as `macshot`, `code-cursor`, and `codex`. | Imported lazily for non-Intel systems. Intel macOS falls back to stable attributes where possible. | `cache.nixos.org` |

## Pinning and Updates

Exact revisions and Nar hashes are recorded in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock). Run `just update` to refresh all inputs. The daily flake-update workflow opens a PR; CI must pass before its squash merge. Because the external inputs are intentionally not made to follow this repository’s nixpkgs pin, their own pins are retained so their binary caches can match.

The project’s own modules do not define replacement derivations for these packages. When a package is missing, add it to the appropriate upstream source and then update the lock file.
