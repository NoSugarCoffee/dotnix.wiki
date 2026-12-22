## Daily Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current target from `USER`, architecture, and operating system.

| Command | Effect |
|---|---|
| `just switch` | Build and activate the current Home Manager configuration. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just show` | Show flake outputs. |
| `just update` | Update flake inputs. |
| `just test` | Run the Python test suite with CI-compatible tools. |

A successful activation retains the current and previous Home Manager and user-profile generations. The weekly Nix job prunes older generations per writable profile and then collects unreferenced store paths. Use `nix store gc` for an immediate store cleanup.

## Inspection and recovery

Use `just build` or `nix flake show` before activation. `just generations` identifies rollback targets. On macOS, [scripts/refresh-macos-apps.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/refresh-macos-apps.sh) refreshes LaunchServices registrations without switching.

#### Configuration Boundaries

Declarative state includes app packages, zsh, proxy variables, Nix settings, macOS LaunchAgents, app placement, and selected Codex/Claude/Pi keys. The following remain machine- or user-controlled:

- Git identity and checkout-specific includes in `~/.gitconfig`.
- Unmanaged shell additions in `~/.zshrc-local` and the existing macOS login profile.
- Unmanaged or undeclared agent settings; activation merges only keys declared by the modules.
- Runtime installations under `~/.asdf`; the asdf module installs Go 1.27.1, Node 26.7.0, Java Temurin JRE 26.0.2+10 plus a Temurin 21 JDK, Maven 3.9.16, and the Lark CLI on activation.
- Host services such as Linux `tailscaled`; macOS permissions for VPN, Accessibility, Screen Recording, and app management.

See [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) for shared activation and platform behavior, and [apps/asdf/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/asdf/default.nix) for runtime installation details.
