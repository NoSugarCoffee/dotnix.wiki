## Package Source Boundaries

The flake keeps packages that nixpkgs lacks outside this repository’s Home Manager modules. [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes both sources through overlays and filters each package against the selected host platform.

| Source | Used for | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI-agent packages such as `antigravity-cli`, `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `codex`, `cursor-agent`, `grok-bot`, `orca`, and `pi` | The list in `llmAgentsPackages` includes only names available for the current system. `pi` is passed separately because it is not available on Intel macOS. | `(cache.numtide.com/redacted) |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages absent from nixpkgs or shipped there only for Linux, including macOS application repacks | Uses published packages for supported systems. On `x86_64-darwin`, where the upstream set lacks an unstable nixpkgs base, the overlay evaluates the package set against the repository’s stable 26.05 package set. | `(nosugarcoffee.cachix.org/redacted) |

Both inputs are intentionally independent of the repository’s nixpkgs input. Their own locked dependency revisions must match the binaries in their caches; updating them is therefore done through the flake lock rather than by adding local derivations.

## Nix Cache Configuration

[`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) configures the user substituter order, including the Numtide and NoSugarCoffee caches, plus the Pi, community, and upstream Nix caches. It also installs the corresponding trusted public keys. On macOS, bootstrap adds the regional mirrors and ensures the daemon trusts the user; on other installations, user-level substituters require equivalent trusted-user configuration before the daemon can use them.

The lock file pins the exact revisions consumed by evaluation. The current lock contains independent revisions for Home Manager, `llm-agents`, `nur-packages`, stable nixpkgs, Darwin nixpkgs, and nixpkgs-unstable; see [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock) for the complete graph.
