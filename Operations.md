## Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current user, system, and flake path, then provides:

| Recipe | Action |
| --- | --- |
| `just switch` | `home-manager switch --flake` for the current target. |
| `just build` | Build the target without activation. |
| `just generations` | Show Home Manager generations. |
| `just show` | Run `nix flake show`. |
| `just update` | Run `nix flake update`. |

Use `just build` to validate a change before activation. The flake must see new package files in the git tree, so stage new files before building. Rollback remains available through Home Manager generations; automatic garbage collection removes generations older than 14 days.

## Configuration Boundaries

Declarative state includes packages, Home Manager files, Codex settings, zsh integration, zellij and kitty configuration, proxy variables, launchd agents, Nix substituters, and activation-time Pi extensions and asdf runtimes. Claude settings are merged: managed keys are refreshed while hooks, plugins, and `/config` values remain machine-owned.

The following remain intentionally local:

- `~/.gitconfig` and git identity, because `includeIf` paths vary by checkout and identity may differ by employer.
- `~/.zshrc-local`, sourced last for private or machine-specific shell settings.
- `~/.config/ccstatusline/settings.json`, which the status line updates itself.
- Claude authentication, plugins, and other keys outside the managed settings subset.
- asdf-installed language versions and project `.tool-versions`; activation installs the declared global versions best-effort.

On macOS, Colima owns its VM state outside the Nix store and starts at login. On Linux, Docker’s daemon is outside this repository; the configuration installs the client and Compose integration.
