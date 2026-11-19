Packages missing from nixpkgs come from dedicated flake inputs rather than local derivations. Their revisions are pinned in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock), and the configured substituters in [apps/nix/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) keep normal activation from compiling cached packages unnecessarily.

| Source | Used for | Platform behavior | Cache |
| --- | --- | --- | --- |
| `llm-agents` (`github:numtide/llm-agents.nix`) | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | Packages are selected only when the input publishes them for the target; x86_64-darwin has no packages from this input. | `cache.numtide.com` |
| `nur-packages` (`github:NoSugarCoffee/nur-packages`) | Packages nixpkgs lacks or ships only for Linux, especially macOS app repacks | Exposed as `pkgs.nosugarcoffee`; supported systems use published packages, while Intel macOS uses the overlay against the project’s 26.05 package set. | `nosugarcoffee.cachix.org` |

The `llmAgentsPackages` list lives in `flake.nix`. `lib.optionals` and attribute checks remove names unavailable on the selected system, so app modules can consume the resulting list without platform-specific package declarations.

`nur-packages` is kept on its own nixpkgs pin because its cache is built against that input. The same principle applies to `llm-agents`: following the project’s nixpkgs would make the package revision mismatch its cache. The lockfile is updated independently as upstream inputs advance.

Additional caches serve related overlays: `pi.cachix.org` and `nix-community.cachix.org` support `pi.nix` and its bun2nix toolchain. On macOS, bootstrap configures trust for these substituters; on other machines, the user must be trusted by the Nix daemon for user-level substituter settings to take effect.
