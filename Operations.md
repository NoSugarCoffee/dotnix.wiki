## Daily Workflow

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the account from `$USER` or `nix eval --raw .#username`, computes the host system, and targets the corresponding Home Manager output.

| Recipe | Purpose |
|---|---|
| `just switch` | Build and activate the current configuration, using `scripts/local-flake.sh` when a local account-specific source is needed. |
| `just build` | Build the activation package without changing the home environment. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all flake inputs. |
| `just test` | Run Python tests with the Nix-provided Bash, rsync, and GNU coreutils. |
| `just nix-proxy` | Configure or remove the macOS Nix daemon proxy; this recipe needs sudo. |

Flake updates are also automated by [`.github/workflows/flake-update.yml`](https://github.com/NoSugarCoffee/dotnix/blob/main/.github/workflows/flake-update.yml), which opens a PR and relies on CI checks before auto-merge.

## Configuration Boundaries

Nix owns installed packages, declarative dotfiles, shell configuration, selected agent settings, launch agents, and platform-specific activation. The `apps/` modules are the unit of ownership and `home.nix` supplies shared macOS app placement and activation behavior.

Machine-local state remains writable where tools need it:

- `~/.zshrc-local` is for local shell additions; an existing `~/.zshrc` should be moved aside before the first switch.
- Git identity is kept in a hand-written `~/.gitconfig` with optional local includes.
- Codex and Claude Code settings are seeded and selectively reconciled; keys outside the managed declarations remain user-owned.
- asdf manages pinned Go, Node.js, Java, and Maven versions in [`apps/asdf/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/asdf/default.nix); Python comes from nixpkgs.
- On macOS, Colima supplies Docker’s VM, Tailscale’s app requires system approval, and app privacy grants may need reapproval after a code-signature change.

The `copyApps` activation copies ordinary bundles to the Home Manager Apps directory and routes bundles with system extensions to `/Applications`. Ownership is tracked with the `home-manager.copied` sentinel so unrelated applications are preserved.
