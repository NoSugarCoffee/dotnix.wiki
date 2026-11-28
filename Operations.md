## Routine Commands

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current account from `$USER` and the platform from the host architecture and OS. It targets the corresponding `homeConfigurations.<user>-<system>` output.

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current configuration, using `scripts/local-flake.sh` when a local account-specific source is needed. |
| `just build` | Build the activation package without changing the home environment. |
| `just generations` | List Home Manager generations. |
| `just show` | Inspect flake outputs. |
| `just update` | Update all flake inputs and the lock file. |
| `just test` | Run the Python test suite with Nix-provided Bash, rsync, and GNU coreutils. |
| `just nix-proxy` | Configure the macOS Nix daemon to route uncached downloads through the proxy; requires sudo. |

For a Linux closure without switching, use the activation package output directly:

```sh
nix build .#homeConfigurations.$(nix eval --raw .#username)-x86_64-linux.activationPackage
```

CI separately evaluates platform closures and runs Nix and Python lint/test checks. Flake updates are opened by the scheduled workflow and merge only after required checks pass.

## Configuration Boundaries

`home.nix` and the `apps/` modules own packages, links, shell configuration, launch agents, and application settings that can be safely declared. The app directory is the unit of composition.

Some tools write state that must remain mutable. Codex and Claude Code files are seeded on first use and only declared keys are reset on activation through [`lib/managed_settings.py`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/managed_settings.py). Pi and other agent settings follow the same installed-program boundary; authored rules, hooks, MCP server lists, and standalone skills belong to [dotai](https://github.com/NoSugarCoffee/dotai).

The shell is managed by the zsh module. Machine-local shell additions belong in an untracked `~/.zshrc-local`. Git identity remains local because checkout-specific `includeIf` paths cannot be represented as one shared immutable file; the repository conditionally includes an untracked `~/.gitconfig-local` when present.

`asdf` installs and exposes Go, Node.js, Java, and Maven under `~/.asdf`; its activation is best-effort because language downloads may require network access or macOS command-line tools. Python is supplied by nixpkgs rather than asdf.

On macOS, application placement, system-extension routing, local signing, and Launch Services refresh are centralized in `home.nix`. On Linux, host services such as `tailscaled` remain outside Home Manager.
