## Package Sources

The configuration uses nixpkgs for the normal package set and two external inputs for packages that nixpkgs lacks, ships late, or does not build for a target platform. Both inputs retain their own pinned package revisions in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock); they intentionally do not follow dotnix’s nixpkgs pin because their binary caches are built against their own pins.

| Source | Used for | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI agent packages such as Codex, Claude Code, Pi, Orca, and Cursor Agent | Packages are selected only when available for the target system; Intel macOS has no llm-agents package set | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Missing or Linux-only nixpkgs packages, especially macOS application repacks | Uses published packages for supported systems; Intel macOS applies the overlay against the pinned 26.05 set and builds locally when needed | `nosugarcoffee.cachix.org` |

## Selection

`flake.nix` defines `llmAgentsPackages` as a list of attribute names and filters that list against the selected system’s package attributes. The same module can therefore be evaluated across all three systems without inventing a derivation for an unsupported platform.

The `extraPackagesOverlay` exposes NUR packages under `pkgs.nosugarcoffee`. Modules consume those attributes conditionally, using `lib.optional` or platform checks when a package is unavailable. This keeps package ownership in the external package projects rather than adding `package.nix` files to dotnix.

## Substituters

[`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) configures the user-level substituter list. It includes the two external caches along with the Pi, nix-community, and NixOS caches. On macOS, bootstrap adds the China mirrors at system level and configures the build-time proxy described by [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix). The daemon must trust the user for user-level substituters to take effect.
