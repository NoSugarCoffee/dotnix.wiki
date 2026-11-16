## Routine Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current system from the host OS and architecture and uses `$USER` (or the flake username fallback) to select the Home Manager configuration.

| Command | Effect |
|---|---|
| `just switch` | Evaluate and activate the current configuration |
| `just build` | Build the activation package without activation |
| `just generations` | Show Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update all locked flake inputs |
| `just test` | Run `tests/` with the CI-compatible Bash, rsync, and coreutils |
| `just nix-proxy` | Configure the macOS daemon's proxy for uncached downloads |

Use `nix flake show` and the explicit `nix build .#homeConfigurations.<name>.activationPackage` form when inspecting a configuration outside the convenience recipes. Run `just test` after activation-script changes.

## Configuration Boundaries

Most user-facing files and program settings are declarative. The `apps/` modules install packages, generate configuration, define launchd/systemd jobs, and link bundled agent skills. The shell is managed; put machine-local shell additions in an untracked `~/.zshrc-local`. Git identity stays in the user-managed `~/.gitconfig` because checkout-specific `includeIf` paths are local.

Codex and Claude Code configuration remains writable: activation seeds missing files and reconciles only keys declared by the relevant managed configuration. asdf installs pinned Go, Node, Java, and Maven runtimes; Python is supplied by nixpkgs. macOS app placement and signing are handled during activation, while Linux daemon setup remains host-managed.

The Nix module configures weekly garbage collection that keeps the newest two generations per profile before collecting unreachable store paths. Nix substituter settings include the project caches and China mirrors; daemon-level trust and proxy setup may require the machine bootstrap or `sudo`.
