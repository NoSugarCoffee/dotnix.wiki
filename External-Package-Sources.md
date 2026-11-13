## Package sources

Packages are normally taken from nixpkgs. Packages that nixpkgs lacks, ships late, or does not build for a target come from two independent flake inputs. Their pins are updated in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

| Source | Contents | Target behavior | Cache |
|---|---|---|---|
| [llm-agents.nix](https://github.com/numtide/llm-agents.nix) | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | Packages are included only when the input exposes the current system; it has no Intel macOS packages. | `cache.numtide.com` |
| [NoSugarCoffee/nur-packages](https://github.com/NoSugarCoffee/nur-packages) | macOS repacks and other packages missing from nixpkgs, under `pkgs.nosugarcoffee` | Prebuilt for the systems it supports; on `x86_64-darwin`, its overlay builds against the repository’s 26.05 nixpkgs. | `nosugarcoffee.cachix.org` |

These inputs intentionally do not follow dotnix’s nixpkgs pin: their binary caches are keyed to their own package revisions and dependency pins. Updating them is therefore a flake-lock operation, not a local package definition. The package overlay also selects `macshot`, `code-cursor`, and `codex` from nixpkgs-unstable on non-Intel targets when needed.

The Nix module configures additional trusted caches for pi and its bun2nix toolchain (`pi.cachix.org` and `nix-community.cachix.org`), as well as the two sources above. On macOS, bootstrap also configures the TUNA and USTC mirrors.
