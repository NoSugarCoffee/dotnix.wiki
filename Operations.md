## Daily Workflow

Use the [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) from the flake root:

| Command | Action |
|---|---|
| `just switch` | Build and activate the configuration for the current user and architecture. |
| `just build` | Build the activation package without changing the active generation. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all flake inputs and lock their revisions. |
| `just test` | Run the Python tests with the CI-compatible shell tools. |
| `just nix-proxy` | Configure the Nix daemon to route uncached macOS downloads through the proxy. |

`just switch` uses `scripts/local-flake.sh`, which supplies a temporary source when the checkout account needs to be injected. For a Linux or macOS build without activation, use the explicit `homeConfigurations.<user>-<system>.activationPackage` output.

## Configuration Boundaries

Home Manager owns packages, linked configuration files, shell setup, launchd/systemd user jobs, and activation scripts. App modules live beside their configuration under `apps/` and are imported automatically.

Some settings intentionally remain writable. Codex and Claude Code files are seeded or merged by `lib/managed_settings.py`; only declared keys are reset on a switch, while trust decisions, plugin state, and other machine-owned values remain. Git identity is local because `~/.gitconfig` uses checkout-specific includes. zsh is managed, with local additions in `~/.zshrc-local`.

The asdf activation installs configured language runtimes, while Nix supplies Python and most system tools. On macOS, activation copies application bundles, signs eligible copies locally when a login keychain exists, and places system-extension bundles in `/Applications`. On Linux, the equivalent garbage-collection job is a systemd user service; macOS uses launchd.

Source: [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), [lib/managed_settings.py](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/managed_settings.py), [apps/codex/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps/codex).
