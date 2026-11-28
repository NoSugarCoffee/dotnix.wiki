## Package Sources

Packages absent from the selected nixpkgs branch are supplied by two flake inputs. The modules consume them conditionally so a package missing on a target is skipped rather than replaced by a local derivation.

| Source | Used for | Cache and platform notes |
|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `pi` where available | Built against its own pinned unstable nixpkgs and served by `cache.numtide.com`; it has no Intel macOS package set. |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for Linux, including macOS application repacks | Served by `nosugarcoffee.cachix.org` for supported systems. Intel macOS uses the overlay against the repository’s 26.05 package base and may build locally. |

`flake.nix` constructs `llmAgentsPackages` by filtering the requested names against `llm-agents.packages.<system>`. Pi is passed separately as `piPackage` because its availability differs from the other agent packages. The `apps/llm-agents` module installs the resulting list.

The `extraPackagesOverlay` exposes the NUR set as `pkgs.nosugarcoffee` and filters it by host availability. App modules use checks such as `pkgs.nosugarcoffee ? agent-access` before adding a package.

## Substituters

[`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) orders the configured caches as follows:

```text
TUNA mirror → USTC mirror → pi.cachix.org → nix-community.cachix.org
→ cache.numtide.com → nosugarcoffee.cachix.org → cache.nixos.org
```

The macOS bootstrap also adds the required system-level mirrors, cache key, and trusted-user configuration. The daemon must trust the user before user-level substituter ordering can affect downloads.
