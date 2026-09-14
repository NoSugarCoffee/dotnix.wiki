## Daily commands

The `justfile` derives the current user, architecture, OS-specific system name, and Home Manager configuration attribute.

| Command | Effect |
|---|---|
| `just switch` | Apply Home Manager for the current platform. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update flake inputs. |

The direct first-switch form is `nix run .#home-manager -- switch --flake .#<username>-<system>`.

## Applying changes

Edit `flake.nix`, `home/home.nix`, `home/zellij/config.kdl`, or a package derivation; run `just build`, then `just switch`. Inspect generations with `just generations`. Activation runs after generation linking and may download asdf runtimes, install the Lark CLI, and install missing Pi extensions; optional failures produce warnings.

## Configuration boundaries

Declarative state includes Codex, zsh, kitty/zellij, proxy variables, package links, macOS launchd agents, and Nix garbage collection. Claude settings merge managed keys into writable `~/.claude/settings.json`, preserving hooks, plugins, and `/config` changes. Git is installed but unmanaged so checkout-specific `includeIf` identity remains local. `~/.zshrc-local` provides a private shell escape hatch, and ccstatusline’s live settings remain writable.

On macOS, Colima starts at login and supplies the Docker daemon in a user-space VM; Linux daemon configuration is outside this Home Manager module. The macOS bootstrap also configures system-level Nix mirrors and trusted-user settings.
