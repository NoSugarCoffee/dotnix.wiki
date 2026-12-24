## Managed Package Categories

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is imported automatically by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Modules cover AI agents, terminals, editors, development languages and CLIs, browsers, screen and chat tools, networking, and desktop utilities. The README is the authoritative package matrix for cross-platform and platform-specific entries.

Most modules use conditional package expressions so unsupported software is omitted on systems where its package is unavailable. macOS application bundles are copied into `~/Applications/Home Manager Apps`; bundles containing system extensions are routed to `/Applications` so macOS can activate them.

## External Package Sources

| Source | Role | Platform behavior | Cache |
|---|---|---|---|
| `llm-agents` | AI-agent packages such as codex, Claude Code, pi, orca, and ccstatusline | Only names published for the selected system are added; no Intel macOS fallback is vendored | `cache.numtide.com`, plus `pi.cachix.org` |
| `nur-packages` | Packages nixpkgs lacks or ships only for Linux, including macOS app repacks | Uses published system packages; Intel macOS uses its overlay against nixpkgs 26.05 where required | `nosugarcoffee.cachix.org` |
| `nixpkgs-unstable` | Newer packages such as macshot and code-cursor | Imported selectively; Intel macOS avoids the unstable package set | Standard nixpkgs caches |

These inputs are intentionally not made to follow dotnix's nixpkgs pin, because their caches depend on their own revisions. Updating them is handled by `nix flake update`.
