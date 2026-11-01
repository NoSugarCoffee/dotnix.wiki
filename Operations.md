## Daily Workflow

Use `just switch` to build and activate the Home Manager configuration for the current user and architecture. The `justfile` resolves the account from `$USER` (or the flake's exported username), constructs `<user>-<architecture>-<system>`, and uses `scripts/local-flake.sh` when a local account-specific source is needed.

| Command | Purpose |
|---|---|
| `just switch` | Apply the configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Inspect flake outputs |
| `just update` | Update flake inputs |
| `just test` | Run the Python test suite with CI-compatible tools |
| `just nix-proxy` | Configure the macOS Nix daemon proxy; requires `sudo` |

The automated flake-update workflow opens a daily PR. CI must pass before its squash auto-merge completes.

## Configuration Boundaries

Home Manager owns packages, zsh, proxy variables, application settings, launch agents, and managed agent configuration. App bundles are copied into `~/Applications/Home Manager Apps`; bundles containing system extensions and explicitly designated system-folder apps are copied to `/Applications` with an ownership sentinel.

Some state intentionally remains writable or machine-local:

- Git identity and checkout-specific includes remain in the user's hand-written `~/.gitconfig`.
- Local shell additions belong in `~/.zshrc-local`.
- Codex and Claude Code settings are seeded and selectively merged; unmanaged keys remain writable.
- asdf installs pinned Go, Node, Java, and Maven versions during best-effort activation.
- Pi extensions are installed imperatively, then managed settings are merged into Pi's writable settings file.

On macOS, Tailscale and Colima require platform-specific launch or system-extension behavior. On Linux, the host owns services such as `tailscaled`.
