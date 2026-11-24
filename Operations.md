## Routine Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the target from the username, operating system, and architecture.

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the Home Manager configuration. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just show` | Show flake outputs. |
| `just update` | Update flake inputs. |
| `just test` | Run the Python test suite with the repository’s development tools. |
| `just nix-proxy` | Configure the macOS Nix daemon to use the configured Clash proxy; requires sudo. |

For a Linux closure check, use `nix build .#homeConfigurations.$(nix eval --raw .#username)-x86_64-linux.activationPackage`. The development shell supplies `just` via `nix develop`.

## Configuration Boundaries

Home Manager owns packages, linked application configuration, shell setup, proxy environment values, launch agents, Nix garbage collection, and the managed keys in Codex, Claude Code, and Pi settings. The Pi activation installs missing extensions, removes superseded sources only after desired extensions are present, and then merges `apps/pi/managed.json`.

Machine-local state remains deliberately writable: Git identity is supplied through a local include, selected agent settings can retain user values outside managed keys, and asdf installs pinned language runtimes during activation. The shell and app placement behavior is platform-specific. Linux services such as the Tailscale daemon remain host-managed; macOS uses launchd and app/system-extension placement.

## Updating Safely

Flake updates are opened by the scheduled workflow and pass CI before auto-merge. A manual `just update` changes the lock file locally. After changing app modules, keep the README managed-package table synchronized. Do not add package derivations here for software provided by `llm-agents` or `nur-packages`.
