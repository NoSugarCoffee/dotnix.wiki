## Managed Package Categories

Each directory in [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) contributes a Home Manager module. Modules place packages in `home.packages` and may also install settings, launch agents, activation hooks, or skill packs shipped with an installed program.

The README’s managed-package table groups the current inventory into AI agents, terminal tools, editors, development tools, browsers, screen recording, networking, and utilities. Most CLI tools are shared by Linux and macOS. Examples include Git, GitHub CLI, Kitty, Zellij, ripgrep, asdf-managed runtimes, Codex, Claude Code, Pi, and OBS Studio.

Platform-specific modules add macOS applications such as Google Chrome, Tailscale’s standalone app, Colima, Cida, DigUp, HeyClicky, and JetBrains Air. Linux-only utility coverage includes CopyQ. Some shared packages are omitted on Intel macOS when their upstream package source does not publish that target.

The new [`apps/heyclicky/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/heyclicky/default.nix) adds HeyClicky when `pkgs.nosugarcoffee` provides it, so unsupported systems skip it automatically.

## External Package Sources

Packages absent from stable nixpkgs are sourced through flake inputs rather than local package definitions:

| Source | Role | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | Prebuilt AI-agent packages such as `apm`, `ccstatusline`, Claude Code/Desktop, Grok Bot, Orca, and Paperclip. | Selected only for systems published by the input; Intel macOS has no package set. | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Missing or Linux-only nixpkgs packages, especially macOS app repacks and HeyClicky. | Uses published packages where available; Intel macOS applies the overlay against pinned nixpkgs 26.05. | `nosugarcoffee.cachix.org` |

The overlay also supplies selected packages from nixpkgs-unstable, including `macshot`, `code-cursor`, and `codex` on non-Intel targets. Package availability is checked in modules with `lib.optional` or equivalent guards.
