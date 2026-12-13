## Package sources

Packages are assembled by the overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). App modules under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) consume the resulting package set and skip packages that are unavailable on the selected system.

| Source | Role | Platform notes | Cache |
| --- | --- | --- | --- |
| nixpkgs 26.05 | Default Linux packages | Used for `x86_64-linux` | `cache.nixos.org` and configured mirrors |
| nixpkgs 26.05 Darwin | Default macOS packages | Used for `aarch64-darwin` and `x86_64-darwin` | `cache.nixos.org` and configured mirrors |
| nixpkgs-unstable | Packages newer than the stable branch, including `macshot` and `code-cursor` | Not evaluated for Intel macOS where the input is unsupported | Standard Nix caches |
| `llm-agents` | Prebuilt AI-agent tools such as Claude Code, Codex, Pi, and Orca | Names are selected only when published for the target system | `cache.numtide.com` |
| `nur-packages` | NoSugarCoffee packages missing from nixpkgs, mainly macOS repacks | Uses published platform packages; Intel macOS can build through its overlay against 26.05 | `nosugarcoffee.cachix.org` |

## `llm-agents` packages

The flake filters the `llm-agents` package set by both system and attribute name. Current names include `antigravity-cli`, `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `cursor-agent`, `grok-bot`, and `orca`; Pi is handled separately because its availability differs by platform. This keeps unsupported packages out of a configuration instead of defining local replacements.

## NoSugarCoffee packages

The overlay exposes `nur-packages` as `pkgs.nosugarcoffee`. On systems with a published package set, it uses those packages directly. When the upstream set lacks `x86_64-darwin`, the overlay filters its package definitions against the Darwin host and builds them with the stable 26.05 package set.

## Substituters

[apps/nix/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) configures ordered substituters for the Tsinghua and USTC mirrors, Pi, Nix community, Numtide, NoSugarCoffee, and the upstream Nix cache. The Numtide and NoSugarCoffee caches are most useful when the lockfile revisions match the package flake revisions. The Nix daemon must trust the user for these user-level substituter settings to take effect.
