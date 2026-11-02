## Routine Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current account from `$USER` (or the flake username) and the target from CPU architecture and operating system.

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current Home Manager configuration |
| `just build` | Build the activation package without changing the environment |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update flake inputs |
| `just test` | Run the Python test suite with the CI-compatible shell tools |
| `just nix-proxy` | Configure the macOS Nix daemon’s proxy routing; requires sudo |

For a direct invocation, `nix run .#home-manager -- switch --flake` can target an explicit configuration. The repository’s automated flake-update workflow opens a PR for input refreshes; CI checks the resulting Linux and macOS builds.

## Configuration Boundaries

The repository manages packages and settings that should move with the installed tools, while intentionally leaving machine-specific state writable:

- `zsh` is configured declaratively; local additions belong in an untracked `~/.zshrc-local`.
- Git is installed, but `~/.gitconfig` and checkout-specific identity remain machine-owned.
- Codex and Claude Code settings are seeded and selectively merged. Managed keys include model, approval/sandbox behavior, proxy values, and selected UI or agent settings; other account and local state remains writable.
- Pi extensions and managed settings are installed during activation, while agent instructions, hooks, and MCP server lists belong to the separate dotai boundary.
- asdf versions are pinned by activation, while project-specific runtime choices can still be selected by asdf.
- macOS app copies, signing, system-extension placement, and launch agents are handled by activation. Linux uses user systemd for Nix garbage collection.

On macOS, `just nix-proxy` or bootstrap may write daemon configuration and needs administrator access. The app-copy activation preserves bundles not owned by Home Manager and uses ownership sentinels for `/Applications` cleanup.
