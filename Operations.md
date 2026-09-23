## Daily Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `USER`, `SYSTEM`, and `CONFIG` from the environment and host platform.

| Command | Effect |
|---|---|
| `just switch` | Run Home Manager for the current target |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update flake inputs |

The equivalent low-level command is `nix run .#home-manager -- switch --flake .#<user>-<system>`. Use `nix build .#homeConfigurations.<config>.activationPackage` when validating an activation without applying it.

## Configuration Boundaries

The Home Manager module owns packages, zsh, session paths, proxy environment, Codex configuration, shared application files, and macOS login agents. Claude Code settings are merged on each switch: declared environment, permissions, model, theme, TUI, remote-control, and status-line keys are reset while hooks, plugins, and other user keys remain writable.

Several values intentionally remain machine-local:

- Git is installed, but `~/.gitconfig` and identity files are unmanaged so `includeIf` can select different identities per checkout.
- An optional `~/.zshrc-local` is sourced after the generated zsh configuration for private or host-specific shell settings.
- Claude plugins and `/config` settings are preserved by the activation merge.
- ccstatusline writes its own widget configuration.
- asdf installs Go, Node, Java, and Maven outside the Nix store; versions are declared in the module and projects may add `.tool-versions`.

On macOS, Colima supplies the Docker daemon in a user-space VM; Home Manager installs the Docker client and starts Colima through a launchd agent. Linux daemon configuration is outside this repository.
