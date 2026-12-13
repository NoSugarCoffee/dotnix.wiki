## Package provenance

The flake combines three package sources:

| Source | Role | Platform notes |
|---|---|---|
| `nixpkgs` / `nixpkgs-darwin` | Standard packages and the Home Manager base | Stable 26.05; the darwin branch is selected on macOS |
| `llm-agents` | Prebuilt AI-agent packages such as Codex, Pi, Claude Code, Orca, and Cursor Agent | Only names shipped for the selected system are included; there are no Intel macOS builds for this set |
| `nur-packages` | Packages nixpkgs lacks or ships only for Linux, including macOS app repacks | Prebuilt for supported systems; Intel macOS falls back to an overlay against 26.05 |

The input definitions and overlay are in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). `llmAgentsPackages` lists agent attributes and skips missing platform attributes. Modules consume NUR packages through `pkgs.nosugarcoffee` with availability checks.

## Binary caches

[`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) orders the configured substituters and trusts their public keys:

- `cache.numtide.com` for `llm-agents` builds.
- `nosugarcoffee.cachix.org` for the NUR packages.
- `pi.cachix.org` and `nix-community.cachix.org` for other community builds.
- `cache.nixos.org` as the general fallback.
- TUNA and USTC mirrors are preferred on the configured desktop setup.

The macOS bootstrap adds system-level cache and trusted-user settings before the first switch, because a per-user configuration is too late for daemon downloads.
