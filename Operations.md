## Routine Commands

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the Home Manager target from the configured user, host architecture, and operating system.

| Recipe | Purpose |
|---|---|
| `just switch` | Build and activate the current configuration. |
| `just build` | Build the activation package without changing the environment. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update flake inputs. |
| `just test` | Run the Python test suite with CI-compatible tools. |
| `just lint` | Run statix, deadnix, nixfmt, Ruff, and ShellCheck. |

For Linux closure checks, use the activation-package build described in [`AGENTS.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/AGENTS.md). Add new app commands to [`ci/key-tools.toml`](https://github.com/NoSugarCoffee/dotnix/blob/main/ci/key-tools.toml) when smoke coverage should include them.

## Configuration Boundaries

The repository manages packages and program settings while leaving selected personal state writable:

- `~/.zshrc` is managed; local shell overrides belong in `~/.zshrc-local`.
- `~/.gitconfig` and checkout-specific identity remain machine-local.
- Codex and Claude settings merge only declared managed keys, preserving writable user settings. `claude-profile NAME` isolates account-bound Claude files.
- asdf activation installs the pinned language runtimes and npm tools; Python is supplied by nixpkgs.
- macOS app placement and launch services are declarative. Docker runs through Colima, and Linux Tailscale’s daemon remains host-managed.
- Proxy values come from [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix); local availability determines whether proxy or direct bootstrap flow is used.

Activation also performs best-effort maintenance such as Pi extension setup, app copying, launch-agent registration, and weekly Nix generation cleanup.
