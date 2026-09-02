## Routine Commands

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) provides the normal interface:

| Command | Effect |
| --- | --- |
| `just switch` | Runs Home Manager for the current user and detected system |
| `just build` | Builds the activation package without applying it |
| `just generations` | Shows Home Manager generations |
| `just update` | Updates all flake inputs |
| `just show` | Displays flake outputs |

The direct equivalent is `nix run .#home-manager -- switch --flake .#<user>-<system>`. `nix flake show` is useful when checking available targets.

## Configuration Boundaries

The generated zsh configuration is managed by Home Manager; machine-specific additions belong in the untracked `~/.zshrc-local`. Git itself is installed but `~/.gitconfig` remains hand-maintained so `includeIf` can select identities per checkout.

Codex configuration is declaratively written to `~/.codex/config.toml`. Claude Code settings are merged during activation: declared proxy, permissions, model, theme, TUI, and remote-control keys are reset, while hooks, plugins, and `/config` changes remain machine-owned. Go, Node, Java, and Maven are installed through an activation step using asdf; Python is supplied by nixpkgs. Switching can continue after best-effort asdf download failures.
