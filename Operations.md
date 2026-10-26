## Common commands

Run these recipes from the repository root:

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current user's configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update all flake inputs |
| `just test` | Run the Python tests with the GNU tools used by CI |
| `just nix-proxy` | Configure daemon proxy routing on macOS; requires sudo |

The recipes derive `USER`, architecture, and the Darwin/Linux target automatically. `switch` and `build` use `scripts/local-flake.sh` so local account injection can be used without changing the tracked username.

## Update workflow

Routine changes are made in an app module under `apps/<name>/`. The module is imported automatically by `home.nix`. Run `just build` to validate an activation package, `just test` for the Python suite, and `just switch` to activate it.

Flake inputs are pinned in `flake.lock`; `just update` refreshes them. The repository also has a daily workflow that opens an input-update PR and relies on CI before squash merging.

#### Configuration Boundaries

Declarative configuration includes packages, shell setup, launchd/systemd user jobs, Nix settings, app placement, and selected tool settings. Each app module owns its related package and activation behavior.

Some state intentionally remains local:

- `~/.zshrc-local` is for machine-specific shell settings; an existing `~/.zshrc` should be moved aside before the first switch.
- Git identity is kept in a hand-written `~/.gitconfig`, with an optional untracked local include.
- Codex and Claude Code settings remain writable. A switch seeds missing files and manages only declared keys.
- asdf manages pinned Go, Node.js, Java, and Maven versions; Python comes from nixpkgs.
- macOS applications may need user approval for Accessibility, Screen Recording, VPN, or system extensions after switching.
