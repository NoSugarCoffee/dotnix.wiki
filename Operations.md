## Everyday commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current account from `$USER` or `.#username`, and derives the target from the host architecture and operating system.

| Command | Effect |
|---|---|
| `just switch` | Build and activate the current Home Manager configuration |
| `just build` | Build the activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Show flake outputs |
| `just update` | Update locked flake inputs |
| `just test` | Run Python tests with the CI bash and rsync versions |
| `just nix-proxy` | Configure daemon downloads through the proxy on macOS; may require sudo |

The switch and build recipes use [scripts/local-flake.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/local-flake.sh), which creates a temporary local flake source when the checkout is not already addressed as a usable flake path.

## Normal workflow

1. Edit an app module, shared Home Manager file, or package pin.
2. Run `just test` for the Python behavior tests.
3. Run `just build` to evaluate and build the target without changing the active generation.
4. Run `just switch` to activate it.
5. Inspect the result with `just generations` and keep or remove generations using Home Manager tooling.

For a new machine, start with [[Getting Started]]. For package placement and platform behavior, see [[Architecture]].

#### Configuration Boundaries

The repository manages the reproducible baseline, but several values intentionally remain writable or machine-local:

- `/.gitconfig` and checkout-specific identity are not generated because `includeIf` paths vary by machine.
- `/.zshrc-local` is the supported place for untracked shell additions; the managed zsh module owns the shared shell configuration.
- Codex and Claude Code activations seed or update only declared keys, leaving the rest of each writable settings file alone.
- asdf installs pinned Go, Node, Java, Maven, and Lark tooling during activation; Python is supplied by nixpkgs.
- On macOS, launchd manages user services such as Colima, Nix garbage collection, Albert, and Scroll Reverser. Linux service management remains host-owned.
- App copies, code-signing identity, privacy grants, proxy availability, and Tailscale system-service setup depend on the host rather than the flake alone.
