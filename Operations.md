## Applying and Inspecting

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `SYSTEM` from the host architecture and operating system, combines it with `USER`, and selects the matching Home Manager configuration.

| Recipe | Effect |
|---|---|
| `just switch` | Build and activate the current target using `scripts/local-flake.sh`. |
| `just build` | Build the activation package without activating it. |
| `just generations` | Show Home Manager generations. |
| `just show` | Inspect flake outputs. |
| `just update` | Update all flake inputs and the lock file. |
| `just test` | Run Python unit tests with the Nix-provided bash, rsync, and coreutils. |
| `just nix-proxy` | Configure or remove macOS daemon proxy routing; this operation may require `sudo`. |

For a Linux closure build equivalent to CI, build the target's `activationPackage` directly. Review the resulting generation before switching when changing activation or app-placement code.

## Configuration Boundaries

The declarative layer owns packages, zsh setup, session paths, proxy variables, launchd/systemd maintenance jobs, Nix garbage collection, and managed portions of Codex and Claude Code configuration. macOS activation also owns Home Manager app copies and LaunchServices refresh behavior.

Machine-local state remains intentionally writable:

- Git identity and checkout-specific `includeIf` configuration stay in `~/.gitconfig`.
- Additional shell settings belong in untracked `~/.zshrc-local`.
- Codex and Claude Code files are seeded and only selected keys are synchronized, preserving account and user-owned data.
- asdf installs pinned Go, Node, Java, Maven, and Lark versions during activation; Python comes from nixpkgs.
- Tailscale's Linux daemon and other host services are outside Home Manager's user scope.

On macOS, app bundles with system extensions or modules that require `/Applications` are copied there and marked as Home Manager-owned. Other bundles stay under `~/Applications/Home Manager Apps`.
