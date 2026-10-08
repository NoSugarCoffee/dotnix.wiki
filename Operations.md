## Daily Workflow

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `SYSTEM` from the host OS and architecture, combines it with `USER`, and selects `USER-SYSTEM` as the Home Manager configuration.

| Recipe | Effect |
|---|---|
| `just switch` | Run the flake’s Home Manager app and activate the current target. |
| `just build` | Build the target activation package without changing the live home. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all locked flake inputs. |

For a dry build before activation, use `just build`; after a successful switch, Home Manager activation runs the managed-settings, language-runtime, Pi-extension, and platform launch-agent steps.

## Configuration Boundaries

The module manages the shared package set, zsh, session PATH and proxy variables, Nix garbage collection, macOS launch agents for Albert, Scroll Reverser, and Colima, and selected Codex and Claude Code keys.

Codex and Claude Code settings remain writable JSON/TOML files. Activation seeds or merges only declared keys, preserving trust decisions and other machine-owned settings. Git configuration is intentionally not managed because identity and `includeIf` rules are checkout-specific. Put machine-only shell additions in an untracked `~/.zshrc-local`.

Go, Node, Java, Maven, and the Lark CLI are maintained through an activation step using asdf; failures are warnings so a network or toolchain problem does not abort the rest of Home Manager activation. Python is supplied by nixpkgs. Pi extensions are installed imperatively under the user profile, with superseded extensions removed only after the desired set is present.
