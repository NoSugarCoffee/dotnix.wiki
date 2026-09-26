## Just Recipes

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `USER`, the current `SYSTEM`, and the Home Manager configuration attribute:

| Recipe | Effect |
|---|---|
| `just switch` | Build and activate the current platform configuration. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all locked flake inputs in `flake.lock`. |

For a first activation, use the explicit `nix run .#home-manager -- switch --flake ...` commands in [[Getting Started]]. Inspect the target with `just show` before applying a fork or a different architecture.

## Configuration Boundaries

Home Manager declaratively owns packages, the managed zsh configuration, kitty and zellij configuration, Codex config, session variables, proxy settings, launch agents, automatic Nix garbage collection, and the activation hooks for asdf runtimes and Pi extensions.

Some state intentionally remains machine-local. Git is installed as a package but `~/.gitconfig` and identity are unmanaged so `includeIf` can select personal or employer identity. `~/.zshrc-local` is sourced after the generated shell configuration for private or machine-specific settings. Claude Code settings are merged: declared environment, permissions, model, theme, TUI, remote-control, and status-line keys are managed while plugin and `/config` state remains writable. `~/.config/ccstatusline/settings.json` is also unmanaged because ccstatusline updates it itself.

On macOS, launchd starts Colima and selected desktop applications. On Linux, Docker's daemon is outside this Home Manager configuration. asdf installs Go, Node, Java, and Maven during activation on a best-effort basis; Python comes from nixpkgs instead of asdf.
