## Daily Commands

The `justfile` derives `SYSTEM` from the host architecture and operating system, then combines it with the configured username to select the matching Home Manager output.

| Command | Purpose |
|---|---|
| `just switch` | Apply the current platform configuration with `home-manager switch`. |
| `just build` | Build the activation package without changing the active generation. |
| `just generations` | List Home Manager generations. |
| `just show` | Inspect the flake outputs. |
| `just update` | Update all flake inputs. |
| `just` | Show the available recipes. |

The direct first switch uses the same runner, for example:

```sh
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin
```

## Applying Changes

Edit `flake.nix` for inputs, system targets, overlays, and the single username; edit `home/home.nix` for packages, files, shell configuration, launch agents, and activation behavior. Use `just build` to validate an activation package before `just switch`. `nix flake show` helps confirm output names, and `just generations` provides rollback points.

Pi extensions and asdf runtimes are reconciled during activation. Runtime downloads and extension installs are best effort and report warnings without aborting the full switch; Pi cleanup waits until every desired extension is installed.

## Configuration Boundaries

The repository owns declarative Home Manager state, including the Codex config, shell setup, session variables, package links, and platform launch agents. The Claude settings activation merges managed keys into a writable `~/.claude/settings.json`, preserving hooks, plugins, and `/config` changes made locally. The Pi extension list is declarative in the module, while Pi stores its installed state under the user profile.

Machine-local state remains intentional:

- `~/.zshrc-local` is sourced last for private or host-specific shell settings.
- Git configuration and identity are unmanaged so `includeIf` can select per-checkout identities.
- `ccstatusline` writes its own widget layout.
- asdf installs and selects runtime versions under `~/.asdf`; project `.tool-versions` files can override selections.
- macOS GUI permissions and activation-time app behavior remain outside the Nix store.

See [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) and [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
