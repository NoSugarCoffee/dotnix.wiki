## Package Sources

The flake combines stable platform packages with two independently pinned sources for software that nixpkgs lacks or does not provide for every target.

| Source | Role | Cache and platform behavior |
|---|---|---|
| `nixpkgs` | Linux base package set, pinned to the 26.05 branch | Uses the standard Nix cache. |
| `nixpkgs-darwin` | macOS base package set, pinned to the 26.05 Darwin branch | Selected because the stable Linux branch can advance before Darwin binaries are cached. |
| `nixpkgs-unstable` | Newer `macshot`, `code-cursor`, and `codex` packages | Imported only where its evaluation is supported; Intel macOS retains stable attributes. |
| `llm-agents` | Prebuilt AI-agent packages including `apm`, `ccstatusline`, Claude Code, Claude Desktop, Grok Bot, Orca, and Pi | Kept on its own nixpkgs pin and served through `cache.numtide.com`; unsupported target attributes are skipped. |
| `nur-packages` | `pkgs.nosugarcoffee` packages, mainly macOS repacks and software absent from nixpkgs | Served through `nosugarcoffee.cachix.org`; Intel macOS uses the overlay against the repository’s 26.05 base when a prebuilt set is unavailable. |

The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes the NUR set under `pkgs.nosugarcoffee` and filters it by platform availability. App modules consume those attributes conditionally, so a package missing on a system does not make the whole configuration fail.

The current lock records `llm-agents` at `f13fb60...`, `nur-packages` at `97e952c...`, and the corresponding nixpkgs revisions in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock). Run `nix flake update` (or `just update`) to move the pins; CI builds the resulting configurations before the automated update PR can merge.

## Binary Caches

`apps/nix/default.nix` configures the cache order used by Home Manager: the TUNA and USTC mirrors, Pi and community caches, `cache.numtide.com`, `nosugarcoffee.cachix.org`, and finally `cache.nixos.org`. The daemon must trust the user for these substituters to apply. The trusted public keys for the Pi, community, Numtide, and NoSugarCoffee caches are managed in the same module.
