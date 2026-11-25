## Managed Categories

The app modules under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) define the user environment. The package inventory is documented in the [README managed-packages table](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).

| Category | Cross-platform examples | Platform-specific examples |
| --- | --- | --- |
| AI and agents | Codex, Claude Code, Pi, APM, Orca, Paperclip, `agent-access` | Availability is filtered per system |
| Terminal and development | Kitty, Zellij, Git, `gh`, Rust, Python, asdf, Android SDK, Just | Colima and CocoaPods on macOS |
| Editors and browsers | Cursor, IntelliJ IDEA | Pulsar, Chrome, Ego Lite on macOS |
| Network and utilities | Clash Verge Rev, inetutils, OBS Studio | Tailscale app and desktop utilities on macOS; CopyQ on Linux |

Home Manager also manages shell configuration, tool settings, launch agents, and activation scripts. macOS application bundles are copied into `~/Applications/Home Manager Apps`; bundles containing system extensions are routed to `/Applications` so macOS can activate them.

## External Package Sources

Packages missing from the selected nixpkgs branch are supplied through flake inputs and an overlay rather than local package definitions.

| Source | Used for | Platform behavior | Cache |
| --- | --- | --- | --- |
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | `apm`, `ccstatusline`, Claude Code/Desktop, `grok-bot`, `orca`, `paperclip`, and Pi | Packages are included only when the input exports them; Intel macOS has no llm-agents packages | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks, including macOS app repacks and `cua-driver` | Uses prebuilt packages for supported systems; Intel macOS falls back to the overlay against the 26.05 package set | `nosugarcoffee.cachix.org` |

The `nosugarcoffee` namespace is installed by `extraPackagesOverlay` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Its packages are filtered for the host platform. The lock file pins both external inputs; run `nix flake update` or `just update` to move their revisions.
