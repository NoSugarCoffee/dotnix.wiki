## Daily Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current `USER`, architecture, operating system, and Home Manager configuration name.

| Command | Effect |
| --- | --- |
| `just switch` | Build and activate the current Home Manager configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update all flake inputs |

The direct equivalent is `nix run .#home-manager -- switch --flake .#<user>-<system>`.

## Configuration Boundaries

Declarative configuration includes packages, zsh, kitty, zellij, session variables, Codex settings, the portable subset of Claude settings, launch agents, and weekly Nix garbage collection. Go and Node track asdf’s latest versions; Maven does too, while default Java and the Java 21 tool are pinned. Activation is best-effort for these downloads.

Git is installed but `~/.gitconfig` and identity remain unmanaged so `includeIf` can select personal or employer identities. A local `~/.zshrc-local` is sourced after managed shell content. Claude hooks, plugins, and `/config` changes remain in the writable machine-owned settings file; Home Manager merges only its declared keys. `ccstatusline` likewise owns its live settings file because its TUI migrates it.

On macOS, launch agents start Albert, Scroll Reverser, and Ping Island. Proxy variables and the user-level Nix substituter order are managed, while bootstrap supplies the system-level trusted-user prerequisite.
