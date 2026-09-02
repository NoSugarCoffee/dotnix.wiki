## Daily Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current user and platform, then selects the matching Home Manager target.

| Command | Effect |
| --- | --- |
| `just switch` | Builds and applies the current configuration |
| `just build` | Builds the activation package without applying it |
| `just generations` | Shows available Home Manager generations |
| `just update` | Updates all flake inputs |
| `just show` | Displays the flake's outputs |

The direct equivalent of `switch` is `nix run .#home-manager -- switch --flake .#<user>-<system>`.

## Configuration Boundaries

Most packages and files are managed declaratively by [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). The generated zsh configuration sources an optional untracked `~/.zshrc-local) last, allowing machine-specific shell settings without changing the repository.

Codex configuration is written to `~/.codex/config.toml), including the model, approval policy, workspace-write sandbox, and Cursor file opener. Claude settings are merged during activation: declared environment, permissions, model, theme, TUI, and remote-control values are reset, while hooks, plugins, and other machine-owned keys are preserved.

Git itself is installed but `~/.gitconfig` is intentionally unmanaged so identities and conditional includes can vary by checkout. asdf installs latest Go and Node versions and pinned Temurin Java components on activation; project-specific versions remain controlled by `.tool-versions).
