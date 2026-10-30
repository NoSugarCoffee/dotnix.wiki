## Daily Workflow

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the target from `$USER` and the host architecture:

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current Home Manager configuration. |
| `just build` | Build the activation package without changing the home. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all flake inputs and `flake.lock`. |
| `just test` | Run the Python activation tests with CI-compatible tools. |
| `just nix-proxy` | Configure or remove the macOS daemon proxy; requires `sudo`. |

Use `nix run .#home-manager -- switch --flake ...` for an explicit target. Inspect the generated activation package with `just build` before a sensitive change. Flake source is the Git tree, so stage new `apps/*` files before building.

## Configuration Boundaries

`home.nix` and app modules manage packages, zsh, application files, launch agents, macOS app copies, and agent settings. The module imports every directory under `apps/`, while machine-specific account values are passed from `flake.nix` or injected by bootstrap.

The existing `~/.zshrc` should be moved aside before the first switch; local shell additions belong in untracked `~/.zshrc-local`. Git identity remains in a hand-written `~/.gitconfig`, with optional local includes. Codex and Claude Code settings stay writable: a switch seeds missing files and updates only keys declared by their managed configuration.

asdf pins Go, Node, Java, and Maven; Python is supplied by nixpkgs. macOS uses launch agents and app placement rules, while Linux host services such as the Tailscale daemon remain outside Home Manager.
