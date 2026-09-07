## Daily Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the username, system, and Home Manager configuration name, then provides these recipes:

| Command | Effect |
| --- | --- |
| `just switch` | Build and activate the current platform configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update flake inputs |

The direct equivalent of `just switch` is `nix run .#home-manager -- switch --flake .#<user>-<system>`. The default Linux target is also exposed as `.#<user>`.

## Configuration Boundaries

The Home Manager module manages packages, zsh, session paths, proxy variables, kitty and zellij configuration, Codex settings, the portable subset of Claude settings, and macOS launch agents. Claude settings are merged during activation so hooks, plugins, and other machine-owned keys survive.

Git is installed but `~/.gitconfig` remains hand-maintained because identity selection uses machine-local `includeIf` paths. An untracked `~/.zshrc-local` is sourced after the generated zsh configuration for machine-specific shell settings.

asdf installs Go and Node at its latest version and Java at explicit Temurin versions during activation. Python comes from nixpkgs. These activation installs are best-effort and do not prevent the Home Manager generation from linking when a download fails.

On macOS, launchd starts Albert, Scroll Reverser, and Ping Island. Linux and macOS receive different desktop packages through platform predicates in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
