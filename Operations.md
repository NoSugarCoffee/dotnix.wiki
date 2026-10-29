## Daily Workflow

Use the recipes in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile):

```sh
just switch       # activate the current platform
just build        # build without activating
just generations  # inspect Home Manager generations
just show         # inspect flake outputs
just update       # refresh flake.lock
just test         # run tests with Nix-provided GNU tools
just nix-proxy    # configure the macOS daemon proxy
```

`switch` and `build` use `scripts/local-flake.sh` so local account injection can be honored. The selected configuration is composed from `$USER`, the host architecture, and the operating system.

## Configuration Boundaries

The repository manages the shared shell, packages, app configuration, launch agents, and most tool settings. zsh is declarative; machine-local additions belong in an untracked `~/.zshrc-local`. Git identity remains in a hand-written `~/.gitconfig` using checkout-specific includes.

Codex and Claude Code settings remain writable. Activation seeds missing files and reconciles only the keys declared by [`apps/codex/managed.toml`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/codex/managed.toml) and [`apps/claude-code/settings.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/claude-code/settings.nix). `claude-profile NAME` keeps account-bound files under `~/.claude-profiles/NAME` and synchronizes shared MCP and project state around each invocation.

Runtime versions for Go, Node, Java, and Maven are pinned by asdf in [`apps/asdf/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/asdf/default.nix); Python is supplied by nixpkgs. On macOS, Colima provides the Docker VM, while Tailscale requires the standalone app and user approval for its VPN/system extension. Linux expects the Tailscale daemon to be managed by the host.
