## Daily workflow

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `SYSTEM` from the host architecture and OS, combines it with `USER`, and uses that value to select the Home Manager configuration.

| Recipe | Effect |
|---|---|
| `just switch` | Build and activate the current target |
| `just build` | Build its activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update all flake inputs |

For a first switch without Just, use `nix run .#home-manager -- switch --flake .#<target>`. The bootstrap path is documented in [[Getting Started]].

## Configuration Boundaries

Nix and Home Manager own packages, generated shell configuration, Codex configuration, the Docker Compose plugin link, proxy variables, Claude’s managed settings, and macOS login agents. Claude settings are merged on each switch so machine-owned hooks, plugins, and `/config` changes survive.

Git identity and `~/.gitconfig` stay unmanaged because identities vary by checkout and use `includeIf` paths. An optional `~/.zshrc-local` is sourced after the generated zsh configuration for machine-specific shell settings. Claude plugins and `/config` values remain local.

asdf manages the declared Go, Node, Java, and Maven installations on activation. Downloads are best-effort and warn on failure. Docker on macOS uses Colima’s user-space Linux VM; Linux Docker daemon configuration is outside this Home Manager project. The macOS bootstrap may configure system-level Nix mirrors and trusted-user settings before the first switch.
