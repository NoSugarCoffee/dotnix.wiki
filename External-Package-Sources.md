## Package Providers

Packages absent from the selected nixpkgs release are supplied by two independent flake inputs. Both are wired in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), and versions move when the flake lock is updated.

| Provider | Role | Platform behavior | Cache |
| --- | --- | --- | --- |
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI-agent tools such as Claude Code, Codex, Pi, Orca, and Cursor Agent | Uses the provider’s own supported systems; unavailable attributes are skipped, including Intel-Mac gaps | `cache.numtide.com` |
| [`nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for Linux, especially macOS repacks | Uses `nur-packages.packages.${system}` where available; Intel macOS evaluates its overlay against the project’s 26.05 package set | `nosugarcoffee.cachix.org` |

The overlay also imports `nixpkgs-unstable` for selected newer packages. On Intel macOS it avoids importing that package set and keeps the stable attributes instead. This prevents evaluation failures while retaining packages such as `macshot` on supported systems.

#### Cache Configuration

[`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) configures substituters for the provider caches, `cache.nixos.org`, and community caches. The relevant public keys are declared alongside them. For daemon-managed Nix, user-level substituters only work when the account is trusted; the macOS bootstrap configures that prerequisite, while other installations may need the equivalent system Nix setting.

The cache order favors the configured regional mirrors on macOS, then provider and community caches, with the upstream Nix cache as fallback. If a package is not available for the target system or its lock revision does not match the cache, Nix builds it locally when the module permits that platform.
