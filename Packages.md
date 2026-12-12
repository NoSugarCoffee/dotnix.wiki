## Managed Package Categories

Each directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The modules add packages and, where needed, config files, launch agents, activation logic, or platform filters.

| Category | Examples | Availability |
|---|---|---|
| AI and agent tools | Codex, Claude Code, Pi, Cursor Agent, Orca, APM, CUA Driver | Mostly cross-platform; some `llm-agents` packages skip Intel macOS |
| Terminal and development | Kitty, Zellij, Git, GitHub CLI, asdf, Python, Rust, Android SDK | Shared tools plus platform-specific Docker/Colima behavior |
| Desktop applications | Chrome, IntelliJ IDEA, Pulsar, OBS, Cida, Albert, Maccy | Primarily Darwin; selected Linux utilities remain available |
| Network and utilities | Clash Verge Rev, Tailscale, telnet, zoxide, CopyQ | Platform modules select the correct app, CLI, or daemon behavior |

Platform checks use the selected package set and `lib.optional`/availability tests, so unsupported packages are omitted rather than forcing a build. macOS app bundles are copied by the activation in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix); bundles with system extensions are routed to `/Applications`.

## External Package Sources

| Source | Role | Cache and platform notes |
|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | Prebuilt AI-agent packages listed in `llmAgentsPackages` | `cache.numtide.com`; no Intel macOS package set |
| [`nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | `pkgs.nosugarcoffee`, including macOS repacks and packages missing from nixpkgs | `nosugarcoffee.cachix.org`; Intel macOS falls back to an overlay against the 26.05 pin |
| nixpkgs and nixpkgs-darwin | Standard packages for Linux and Darwin | `cache.nixos.org` plus configured mirrors |

The external inputs retain their own pins because their binary caches are built against those revisions. Update them with `nix flake update`; no local `package.nix` is added to dotnix for these packages.
