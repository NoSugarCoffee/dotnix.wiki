## Daily Workflow

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `CONFIG` as `$USER` plus the host architecture and OS. It uses [`scripts/local-flake.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/local-flake.sh) for account-aware local evaluation.

| Recipe | Purpose |
|---|---|
| `just switch` | Build and activate the current Home Manager configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update all flake inputs and the lock file |
| `just test` | Run the Python test suite with CI-compatible shell tools |
| `just nix-proxy` | Configure the macOS Nix daemon proxy; requires sudo |

For Linux closure verification, build `homeConfigurations.<username>-x86_64-linux.activationPackage`. Linting and tests are documented by the CI workflow and should use the flake development shell where applicable.

## Configuration Boundaries

`home.nix` imports every app module and manages packages, shell paths, proxy variables, agent settings, launch services, Nix GC, macOS app copying, and activation tasks. The app modules keep program-specific configuration beside the package declaration.

Machine-local boundaries are deliberate:

- Git identity and checkout-specific `includeIf` rules remain in a hand-written `~/.gitconfig`; an optional untracked local config is included by Home Manager.
- Codex and Claude Code files remain writable. Activation seeds them and merges or resets only keys declared in [`apps/codex/managed.toml`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/codex/managed.toml) and [`apps/claude-code/settings.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/claude-code/settings.nix).
- asdf installs pinned Go, Node, Java, Maven, and Lark runtimes during activation; Python is supplied by nixpkgs.
- Docker is a client on Linux and uses a Colima launch agent on macOS. Tailscale uses a host-managed daemon on Linux and its standalone app on macOS.
- macOS copies Home Manager apps into `~/Applications/Home Manager Apps`, while system-extension bundles are placed in `/Applications` and tracked with ownership sentinels.
