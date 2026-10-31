## Package Providers

The flake keeps package providers separate so each provider can use the revisions and caches for which its binaries were built.

| Source | Role | Platform notes | Cache |
|---|---|---|---|
| `nixpkgs` (`nixos-26.05`) | Main packages and Home Manager base | All three supported targets | `cache.nixos.org` and configured mirrors |
| `nixpkgs-unstable` | Selected newer `macshot`, `code-cursor`, and `codex` packages through the overlay | Used where the stable branch lags; Intel macOS remains supported by the main overlay | Nixpkgs caches |
| `llm-agents` | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | Package names are selected only when the target system provides them; no Intel macOS package set is assumed | `cache.numtide.com` |
| `nur-packages` | Missing nixpkgs packages and repacked applications, exposed as `pkgs.nosugarcoffee` | Prebuilt for supported upstream systems; Intel macOS uses an overlay against 26.05 and builds locally when necessary | `nosugarcoffee.cachix.org` |

## Configuration

`flake.nix` defines `extraPackagesOverlay`, imports the package sets per target, and filters AI-agent names against the selected `llm-agents` package set. App modules use `lib.optional` or `lib.filter` around NUR attributes so a package absent on a platform does not break evaluation.

The lock file pins every input. Update it with `nix flake update` or `just update`; the daily flake-update workflow opens a PR and CI validates it before merge.
