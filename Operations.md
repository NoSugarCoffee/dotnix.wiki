## Daily Workflow

Use the `just` recipes from a flake development shell:

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the configuration for the current OS and architecture |
| `just build` | Build the activation package without changing the current home |
| `just generations` | List Home Manager generations |
| `just show` | Inspect flake outputs |
| `just update` | Update all flake inputs |
| `just test` | Run the Python tests with the repository’s CI tools |
| `just nix-proxy` | Configure the Nix daemon’s macOS proxy; requires `sudo` |

The target is derived from `USER`, host architecture, and operating system. `local-flake.sh` prepares a local source when account injection is needed.

```mermaid
flowchart LR
  Edit["Edit app module"] --> Check["just test"]
  Check --> Build["just build"]
  Build --> Switch["just switch"]
  Switch --> Generation["New Home Manager generation"]
```

For a new machine, use [[Getting Started]] first. Keep source changes staged before Nix builds when newly created app files must be included in the flake source.

## Configuration Boundaries

Declarative configuration covers packages, zsh, app settings, launch agents, proxy values, Nix behavior, and supported agent settings. `home.nix` imports app modules automatically, so adding an app is normally adding `apps/<name>/`.

Machine-local boundaries are intentional: Git identity is included from an untracked `~/.gitconfig-local`; zsh local overrides belong in `~/.zshrc-local`; Codex and Claude Code settings remain writable while managed keys are seeded or reconciled; and asdf installs pinned language runtimes into the user environment. macOS app copies and permissions are handled during activation, while Linux services remain host-managed.
