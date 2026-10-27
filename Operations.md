## Everyday workflow

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `CONFIG` from `$USER`, CPU architecture, and OS, then uses `scripts/local-flake.sh` so local account substitutions are honored.

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current platform Home Manager configuration. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all flake inputs. |
| `just test` | Run the Python tests with the CI-compatible shell tools. |
| `just nix-proxy` | Configure the macOS Nix daemon to use the Clash proxy; requires sudo. |

Use `nix eval --raw .#username` to inspect the flake’s default account. The `show` and `build` recipes are useful for checking target selection before activation.

## Configuration Boundaries

The repository manages packages, zsh, proxy variables, app configuration, Home Manager activation, macOS app placement, Nix garbage collection, and selected launch agents.

Machine-local state remains writable where tools own mutable data. Git identity is kept in a user config and optional local include. Codex and Claude Code settings are seeded and only declared keys are merged; other keys remain user-owned. Claude profiles keep account credentials separate while sharing common configuration.

asdf activation installs the configured Go, Node, Java, Maven, and Lark CLI versions on a best-effort basis, and exposes its shims ahead of Homebrew. Python is supplied by nixpkgs rather than compiled by asdf.

On macOS, Colima provides the Docker VM and Tailscale is the standalone app plus its CLI. On Linux, Docker and Tailscale daemons are host-managed. App privacy grants may require reapproval when a signing identity changes.
