## Sources

Packages that are absent from the selected nixpkgs branch are supplied by two flake inputs. They remain separate from the repository’s own modules so updates can be made with `nix flake update` and consumed from the corresponding binary cache.

| Source | Used for | Availability and cache |
| --- | --- | --- |
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI-agent packages such as `antigravity-cli`, `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `cursor-agent`, `grok-bot`, `orca`, and `pi` | Packages are selected only when the target system exposes them. Builds are served from [`cache.numtide.com`]((cache.numtide.com/redacted) the input keeps its own nixpkgs pin so the cache can match. |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for Linux, including macOS app repacks | Exposed as `pkgs.nosugarcoffee`; Apple Silicon and Linux packages are cached at [`nosugarcoffee.cachix.org`]((nosugarcoffee.cachix.org/redacted) On x86_64 Darwin, the overlay builds supported packages against the repository’s 26.05 package base. |

The exact revisions and hashes are locked in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock). The `llm-agents` lock entry was updated by the latest flake-update PR; changing that pin can change which agent versions and platform packages are available.

## Integration

The [`extraPackagesOverlay`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) adds the NUR namespace and target-specific packages to the selected package set. App modules use availability checks such as `lib.optional (pkgs.nosugarcoffee ? package) ...`, so a package missing on a platform is omitted instead of forcing an unsupported derivation.

The [`llm-agents` module](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/llm-agents/default.nix) receives the filtered `llmAgentsPackages` list from the flake. The Pi module receives `piPackage` separately because Pi has a narrower platform matrix. This keeps platform gaps explicit while allowing one Home Manager module layout across Linux and macOS.

## Cache configuration

[`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) configures trusted substituters and public keys for the Nix cache sources. The cache order is part of the managed Nix configuration; if a package is not available from a configured cache, Nix falls back to the normal substituters or builds it locally according to the package’s platform support.
