## Applying and Inspecting

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the username, system, and Home Manager configuration target automatically:

```sh
just switch       # activate the current target
just build        # build its activation package
just generations  # list Home Manager generations
just show         # inspect flake outputs
just update       # update flake.lock inputs
```

The equivalent switch is nix run .#home-manager -- switch --flake .#(username)-(system). just build does not modify the active home.

## Configuration Boundaries

Home Manager manages packages, zsh, session variables, proxy/no-proxy values, selected tool settings, application links, macOS launch agents, and Nix garbage collection. Codex and Claude settings are merged into writable files: declared keys are seeded or reset, while application-owned keys remain machine-local.

The following remain intentionally local or best-effort:

- Git identity and checkout-specific includeIf rules are hand-written.
- ~/.zshrc-local is untracked and is sourced alongside the managed shell.
- Codex and Claude trust decisions, plugin toggles, and other undeclared settings survive activation.
- asdf installs and updates language runtimes during activation; failures warn and do not abort the switch.
- macOS launch agents start Albert, Scroll Reverser, and Colima at login. Linux Docker is outside this configuration.
- Nix garbage collection removes generations older than 14 days.

On macOS, Home Manager copies applications into a writable user location where required by updaters. In particular, Ego Lite's browser helper searches writable app bundles, while OBS's virtual camera still requires an app under /Applications and is therefore not installed by this configuration.
