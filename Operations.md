## Daily commands

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current architecture and OS, then targets `<USER>-<arch>-<darwin|linux>`.

| Command | Effect |
|---|---|
| `just switch` | Build and apply the current Home Manager configuration. |
| `just build` | Build the activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all flake inputs and `flake.lock`. |

`switch` and `build` call [`scripts/local-flake.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/local-flake.sh). When the checked-out account and home directory already match `$USER`, it returns the checkout directly. Otherwise it creates a fresh cache copy from Git-tracked files, injects the current account and home path, and returns a `path:` flake reference. New files must be staged before Nix can see them as part of a Git flake.

## Configuration Boundaries

The repository deliberately separates reproducible defaults from writable or machine-specific state:

- `programs.zsh` is managed. Put private additions in `~/.zshrc-local`; move an existing `~/.zshrc` before the first switch.
- Git identity is not managed by the public configuration. Keep checkout-specific identity in a hand-written `~/.gitconfig` using conditional includes.
- Codex and Claude Code settings are seeded and selectively managed so their live files remain writable. Managed keys come from [`apps/codex/managed.toml`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/codex/managed.toml) and [`apps/claude-code/settings.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/claude-code/settings.nix).
- asdf installs the configured Go, Node, Java, Maven, and Lark CLI toolchain during activation. Python is provided by nixpkgs.
- macOS apps are copied out of the store. System-extension bundles go to `/Applications`; other bundles go to `~/Applications/Home Manager Apps`. Signing and bundle ownership are handled by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
- Colima is the macOS Docker runtime. Linux Docker daemon management remains a host/system concern.

## Inspecting changes

Use `just build` to evaluate an activation package without changing the active generation, `just show` to inspect outputs, and `just generations` to compare available Home Manager generations before cleanup or rollback.
