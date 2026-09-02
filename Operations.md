## Daily Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `CONFIG` from the current OS, architecture, and username.

| Command | Effect |
|---|---|
| `just switch` | Build and apply the current Home Manager configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update locked flake inputs |

The underlying first switch is `nix run .#home-manager -- switch --flake .#<username>-<system>`. `just` is available from the development shell and is installed by the home module.

## Configuration Boundaries

The declarative module manages packages, zsh, `home.sessionPath`, Codex settings, selected Claude Code settings, translation keybindings, and macOS LaunchAgents.

Git itself is installed but `~/.gitconfig` remains hand-managed so `includeIf` can select identities per checkout. Machine-specific shell settings belong in an untracked `~/.zshrc-local`, which the generated zsh configuration sources last.

Go and Node track asdf's latest versions; Java uses explicit Temurin builds and Maven is also installed through asdf activation. Python is selected from nixpkgs with pip and IPython rather than built by asdf. Claude hooks, plugins, and `/config` changes remain machine-owned while the activation merge resets only the portable managed keys.

## Translation Shortcut

The configured kitty binding runs `translate-selection` in an overlay: `Cmd+Shift+T` on macOS and `Ctrl+Shift+Alt+T` on Linux. Kitty selection or the system clipboard supplies the text, and the command chooses Chinese or English based on whether the input contains CJK characters.
