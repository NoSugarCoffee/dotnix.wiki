## Daily Workflow

The repository exposes Home Manager configurations through `just` recipes. The target is derived from the current `$USER`, CPU architecture, and operating system; `scripts/local-flake.sh` supplies a temporary account-specific flake when needed.

```mermaid
flowchart LR
  A[Edit configuration] --> B[just test]
  B --> C[just build]
  C --> D[just switch]
  D --> E[Home Manager generation]
```

| Command | Purpose |
|---|---|
| `just switch` | Apply the current platform's Home Manager configuration. |
| `just build` | Build the activation package without changing the active generation. |
| `just generations` | List Home Manager generations available for rollback. |
| `just show` | Inspect the flake's exported apps, configurations, and development shells. |
| `just update` | Update all flake inputs and the lock file. |
| `just test` | Run the Python test suite with the CI-compatible Bash, rsync, and coreutils. |

See the [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) for recipe definitions and [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) for the Home Manager module assembled by each target.

## Verification and Maintenance

Use `just build` to validate an activation package before switching. Flake input updates are also performed by the repository's automated update workflow; the resulting lock-file changes should be reviewed together with CI results. Home Manager schedules weekly Nix garbage collection and retains the newest two generations per writable profile.

#### Configuration Boundaries

Most applications, shell behavior, proxy values, launch agents, and platform package selection are declared in Nix and applied by Home Manager. The activation logic also copies macOS application bundles, routes system-extension bundles to `/Applications`, and manages agent configuration files.

Some state intentionally remains writable or machine-local:

- Git identity and checkout-specific includes remain in a hand-written `~/.gitconfig`.
- Local zsh additions belong in the untracked `~/.zshrc-local`; Home Manager owns the generated shell configuration.
- Claude Code and Codex settings are seeded and selectively merged, so user-owned keys remain editable. Codex-managed keys include the `gpt-6.2-sol` model, an 872,000-token context window, no approval prompts, `danger-full-access`, file-backed MCP OAuth credentials, and disabled memories.
- asdf installs the pinned language runtimes during activation; Python is supplied by nixpkgs instead.
- On macOS, app copies, signing identity, keychain access, system extensions, and privacy approvals depend on the local machine. On Linux, services such as `tailscaled` remain host-managed.

The managed Codex values are defined in [apps/codex/managed.toml](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/codex/managed.toml), while the merge behavior is implemented by Home Manager activation.
