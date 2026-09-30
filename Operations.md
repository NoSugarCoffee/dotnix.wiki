The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `USER`, the host system, and the Home Manager configuration name automatically.

| Recipe | Effect |
| --- | --- |
| `just switch` | Build and activate the current Home Manager configuration |
| `just build` | Build its activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Show flake outputs |
| `just update` | Update flake inputs |

The equivalent direct command is `nix run .#home-manager -- switch --flake .#<user>-<system>`. The flake's `devShells` exposes Just for each supported system.

## Configuration Boundaries

Home Manager manages the shell, session path, zsh aliases, zellij configuration, Nix user configuration, packages, application links, and macOS launchd agents. The activation steps also install asdf languages and Pi extensions best-effort, seed and merge Codex settings, and merge the declared Claude settings into the writable settings file.

Machine-local ownership is intentional:

- `~/.gitconfig` remains unmanaged because identity and `includeIf` paths differ by checkout and employer.
- `~/.zshrc-local` is sourced after the generated zsh configuration for private machine-specific settings.
- Codex trust decisions and non-managed configuration remain in `~/.codex/config.toml`.
- Claude hooks, plugins, and other keys outside the managed subset remain writable.
- ccstatusline's widget layout remains in its user settings.

On macOS, Colima is started as a user launchd agent and provides the Docker daemon VM; Home Manager installs only the Docker client and Compose.
