## Daily Workflow

Use the recipes in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile):

| Command | Result |
|---|---|
| `just switch` | Builds and activates the current platform configuration. |
| `just build` | Builds the activation package without switching. |
| `just generations` | Lists Home Manager generations. |
| `just show` | Displays flake outputs. |
| `just update` | Updates flake inputs. |
| `just test` | Runs the Python test suite with the CI-compatible shell tools. |
| `just nix-proxy` | Configures the macOS Nix daemon to use the configured proxy; requires sudo. |

The `switch` and `build` recipes call [`scripts/local-flake.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/local-flake.sh), which allows a local account-injected flake to be used where needed.

## Configuration Boundaries

Home Manager owns packages, module configuration, application files, launch agents, and activation behavior. Every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is imported automatically by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

Some state intentionally remains writable or machine-local:

- Git identity is supplied through an optional untracked `~/.gitconfig-local` include.
- Existing zsh customization belongs in `~/.zshrc-local`.
- Codex and Claude Code settings are seeded and selectively managed, leaving other keys writable.
- asdf installs pinned Go, Node, Java, and Maven runtimes under the user environment.
- macOS app placement, code signing, system extensions, and permissions are handled during activation and by the operating system.

For proxy-dependent macOS downloads, the daemon configuration is separate from the shell environment; use the bootstrap flow or `just nix-proxy` to configure it.
