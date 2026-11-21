## Daily Workflow

Use the recipes in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile):

| Recipe | Effect |
|---|---|
| `just switch` | Build and activate the current user/platform configuration, using `scripts/local-flake.sh` when local account injection is needed. |
| `just build` | Build the activation package without activating it. |
| `just generations` | List Home Manager generations. |
| `just show` | Display the flake outputs. |
| `just update` | Update `flake.lock`. |
| `just test` | Run Python tests with Nix-provided Bash, rsync, and coreutils. |
| `just nix-proxy` | Configure the macOS Nix daemon to use the proxy; requires `sudo`. |

For CI-equivalent validation, run `nix develop -c just test`. Linux closure builds use the target activation package under `homeConfigurations`.

## Configuration Boundaries

`home.nix` and the app modules manage packages, Home Manager links, shell behavior, platform application placement, and activation tasks. App bundles with system extensions are copied to `/Applications`; other macOS bundles go to `~/Applications/Home Manager Apps`.

The generated zsh configuration sources an optional untracked `~/.zshrc-local`. Git identity remains in a hand-written `~/.gitconfig` because `includeIf` paths are checkout-specific. Machine-owned agent files remain writable: activation seeds and updates only declared keys in Codex, Claude Code, and Pi settings, preserving trust decisions and other runtime state.

`asdf` activation installs the declared Go, Node, Java, and Maven versions; Python is provided by nixpkgs. Linux Tailscale expects a host-managed `tailscaled` service, while macOS uses the standalone app and its VPN extension. See [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) for activation and app placement behavior.
