## Routine commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `USER`, CPU architecture, and OS to select the matching Home Manager output.

| Command | Effect |
|---|---|
| `just switch` | Build and activate the current configuration, using `scripts/local-flake.sh` when local account injection is needed. |
| `just build` | Build the activation package without changing the current environment. |
| `just generations` | Show Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all flake inputs. |
| `just nix-proxy` | Configure the Nix daemon's uncached-download proxy on macOS; requires sudo. |
| `just test` | Run the Python test suite with the shell tools used by CI. |

A normal update cycle is: inspect with `just show`, update with `just update`, run `just test`, build with `just build`, and activate with `just switch`.

## Configuration Boundaries

The repository manages packages, shell setup, app configuration, launch agents, and selected settings. `home.nix` imports all app modules automatically. Activation also copies macOS bundles and refreshes app registration while preserving bundles it does not own.

Machine-local values remain outside the declarative files where they are intentionally mutable:

- `~/.zshrc-local` is for shell additions; the managed zsh configuration owns the main shell setup.
- Git identity is supplied through a user-local `~/.gitconfig-local` include rather than committed configuration.
- Codex and Claude Code settings are seeded and selectively merged; keys outside the managed declarations remain writable.
- Claude profiles keep per-account state under `~/.claude-profiles/NAME` while sharing the rest of `~/.claude`.
- asdf installs pinned Go, Node, Java, and Maven versions during activation; project-specific versions can still come from `.tool-versions`.

Platform-specific services remain host responsibilities where required: Linux must provide the system `tailscaled` service, while macOS permissions for VPN, Accessibility, Screen Recording, and app management must be granted by the user.
