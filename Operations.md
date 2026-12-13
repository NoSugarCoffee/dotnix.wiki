## Daily workflow

`just` selects `USER` from the environment, derives `SYSTEM` from the host, and targets `<username>-<architecture>-<platform>` in the flake. When a local checkout needs account injection, `switch` and `build` use [`scripts/local-flake.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/local-flake.sh).

| Recipe | Purpose |
|---|---|
| `just switch` | Build and activate the current Home Manager configuration |
| `just build` | Build its activation package without changing the home |
| `just generations` | List Home Manager generations |
| `just show` | Inspect flake outputs |
| `just update` | Update all flake inputs |
| `just test` | Run the Python tests with CI-compatible shell tools |

The recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). Use `nix develop -c just test` when `just` is available only through the development shell.

## Configuration Boundaries

Most packages and application settings are declarative, but some state is intentionally local:

- `home.nix` imports every app module and manages the shell, packages, activation, and platform services.
- Git identity remains in a hand-written `~/.gitconfig`; a local include can be used without committing identity data.
- Codex and Claude Code settings are seeded and selectively merged, leaving their writable runtime state intact.
- asdf pins Go, Node.js, Java, and Maven; Python is provided by nixpkgs rather than compiled by asdf.
- macOS apps are copied from the store into Home Manager's application directory. Bundles with system extensions go to `/Applications`; ownership is tracked so unrelated apps are not overwritten.
- Docker uses Colima on macOS and the host daemon on Linux. Tailscale likewise has platform-specific app/daemon behavior.
- Agent instructions, authored skills, hooks, and MCP server lists belong to [dotai](https://github.com/NoSugarCoffee/dotai), not this repository.

See [`AGENTS.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/AGENTS.md) for repository boundaries and activation details.
