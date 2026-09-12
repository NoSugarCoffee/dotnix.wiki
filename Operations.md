## Applying and inspecting the configuration

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current `USER`, architecture, operating system, and Home Manager configuration name automatically.

| Command | Effect |
| --- | --- |
| `just switch` | Build and activate the current Home Manager configuration. |
| `just build` | Build the activation package without changing the home environment. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all flake inputs. |

Equivalent direct commands use `nix run .#home-manager -- switch --flake .#<user>-<system>`. The available systems are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

## Activation behavior

Home Manager writes the Codex configuration, Docker Compose plugin link, session paths, proxy variables, shell configuration, and macOS launchd agents. Activation also merges the managed subset of Claude settings into the writable `~/.claude/settings.json`, preserving hooks, plugins, and `/config` changes. Pi extensions are installed into the user Pi directory after switching.

The asdf activation installs or selects the configured Go, Node, Java, and Maven versions on a best-effort basis. It runs after generation links are created, so a slow download does not delay the initial creation of managed files.

## Managed versus machine-local settings

- Home Manager manages packages, shell options, proxy defaults, launchd agents, Codex settings, and shared tool paths.
- Git is installed but `~/.gitconfig` and identity remain machine-owned so `includeIf` can select personal or employer identities.
- `~/.zshrc-local` is intentionally untracked and is sourced after the generated zsh configuration for private shell settings.
- Claude plugins and `/config` values remain machine-owned while declared environment, permissions, model, theme, TUI, remote-control, and status-line keys are reapplied on each switch.
- asdf owns runtime installations and project `.tool-versions` files can override the user defaults.
- macOS desktop bundles and Colima state live outside the Nix store after activation; Linux Docker daemon setup is outside this repository.

The practical daily workflow is to change the Nix expressions, run `just build` to validate evaluation and construction, then use `just switch` to activate the result.
