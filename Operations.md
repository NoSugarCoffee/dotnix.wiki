## Daily Workflow

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current user and system, then selects the matching Home Manager output.

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current platform configuration |
| `just build` | Build the activation package without changing the home |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update all flake inputs and `flake.lock` |
| `just test` | Run the Python test suite with CI-compatible shell tools |
| `just lint` | Run statix, deadnix, nixfmt, ruff, and shellcheck |

For a direct build, use `nix build .#homeConfigurations.$(nix eval --raw .#username)-x86_64-linux.activationPackage` on Linux. Home Manager retains the current and previous working generations; `just generations` shows rollback targets.

## Configuration Boundaries

The repository manages packages and program settings declaratively, while preserving selected machine-local state. [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports every app module and handles shared macOS application placement.

- zsh is managed; place machine-specific additions in an untracked `~/.zshrc-local`.
- Git identity is local. `~/.gitconfig` is hand-written so `includeIf` can select per-checkout identities.
- Codex and Claude Code settings remain writable. Activation seeds missing files and resets only keys declared in the managed configuration.
- `asdf` installs the configured language runtimes during activation; Go and Node track the selected latest versions, while Java and Maven use explicit versions.
- macOS uses launchd and copied app bundles; Linux uses user systemd where modules define services. Tailscale requires the host daemon on Linux and system-extension approval on macOS.
