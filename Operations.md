## Apply and inspect

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `CONFIG` from the current username, CPU architecture, and operating system. The default target lists available recipes.

| Command | Effect |
| --- | --- |
| `just switch` | Runs Home Manager and applies the current platform configuration. |
| `just build` | Builds the Home Manager activation package without switching. |
| `just generations` | Lists Home Manager generations. |
| `just show` | Displays flake outputs. |
| `just update` | Updates locked flake inputs. |

The underlying switch target is `nix run .#home-manager -- switch --flake .#<username>-<system>`. The bare username output is the Linux configuration for compatibility; Darwin targets include their architecture suffix.

## Configuration Boundaries

Home Manager owns packages, the generated zsh setup, session variables, the Codex config, Claude's managed settings subset, selected launch agents, and activation hooks. It places `~/.asdf/shims` and `~/.local/bin` on the managed session PATH.

Git is installed as a package, but `~/.gitconfig` is deliberately machine-local because identity changes by checkout and `includeIf` requires a local path. A conditional untracked `~/.gitconfig-local` supplies work-specific identity without entering the repository.

Claude Code settings remain a writable file: activation merges proxy, permission, model, theme, TUI, remote-control, and status-line keys while preserving hooks, plugins, and `/config` changes. ccstatusline owns its own widget layout.

The managed zsh sources `~/.zshrc-local` last, allowing machine-specific shell settings and private environment values. asdf manages Go, Node, Maven, and Java installations during activation; Python is provided by nixpkgs. The language installation step is best-effort and warns on network or build failures.

On macOS, launch agents start Albert, Scroll Reverser, and Ping Island at login. The bootstrap script manages Nix substituters separately from Home Manager and may require a daemon restart and a new terminal.
