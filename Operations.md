## Applying the configuration

`just` derives the target from the current user, CPU architecture, and operating system. Apply the Home Manager configuration with:

```sh
just switch
```

The switch resolves account-specific settings through [`scripts/local-flake.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/local-flake.sh) and activates the selected Home Manager output.

```mermaid
flowchart LR
  A[Edit modules] --> B[just build] --> C[just switch] --> D[Generation]
```

Use `just build` to build without activating. `just generations` lists generations; `just show` lists flake outputs.

## Just recipes

| Command | Purpose |
|---|---|
| `just switch` | Apply the configuration. |
| `just build` | Build without switching. |
| `just generations` | List Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update flake inputs. |
| `just test` | Run Python tests with CI-compatible Bash, rsync, and GNU coreutils. |

The recipes are defined in [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). Input updates are also automated by [`.github/workflows/flake-update.yml`](https://github.com/NoSugarCoffee/dotnix/blob/main/.github/workflows/flake-update.yml).

## Managed agent settings

Agent settings remain writable because applications store their own state. Activation seeds missing files and synchronizes only explicitly managed keys. [`apps/codex/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/codex/default.nix) merges [`apps/codex/managed.toml`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/codex/managed.toml) into `~/.codex/config.toml`, preserving other user settings. The managed Codex profile selects `gpt-6.2-sol`, sets an 872,000-token context window, disables approval prompts and memories, uses `danger-full-access`, and stores MCP OAuth credentials in a file.

## Configuration boundaries

Home Manager owns packages, shell setup, activation tasks, proxy configuration, platform services, and settings declared by app modules. Machine-local state remains outside declarative links where applications need to write:

- `~/.zshrc-local` contains local shell additions beside managed zsh configuration.
- Git identity stays in a user-written `~/.gitconfig` and optional conditional includes.
- Codex and Claude Code retain application-owned settings outside declared managed keys.
- asdf installs and maintains pinned language runtimes during activation.
- macOS app placement, system extensions, Launch Services, and permissions remain platform-specific.

Top-level activation and platform routing are in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Nix garbage collection and substituters are configured by [`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix).
