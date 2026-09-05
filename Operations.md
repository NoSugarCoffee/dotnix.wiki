The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `USER`, the host system, and the Home Manager configuration name. Run commands from the repository root.

| Recipe | Purpose |
| --- | --- |
| `just switch` | Apply the current Home Manager configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Show flake outputs |
| `just update` | Update all flake inputs |
| `just` | List available recipes |

The normal workflow is to update inputs when needed, run `just build` to validate evaluation and compilation, then run `just switch`. Use `just generations` to inspect prior activations.

## Configuration Boundaries

Declarative settings include the Home Manager package set, zsh, the Codex TOML file, selected Claude Code settings, kitty and zellij behavior, and macOS launch agents. Claude Code's managed settings are merged into a writable `~/.claude/settings.json`; hooks, plugins, and other machine-written keys are preserved.

Git is installed but its configuration and identity remain machine-local. A final untracked `~/.zshrc-local` is sourced for private shell settings. asdf manages Go, Node, Java, and Maven during activation on a best-effort basis, while Python comes prebuilt from nixpkgs. macOS launch agents start Albert, Scroll Reverser, and Ping Island at login. Proxy values and other environment behavior are declared in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
