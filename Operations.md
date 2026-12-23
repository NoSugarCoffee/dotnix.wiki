## Routine Commands

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) is the normal interface:

| Command | Effect |
|---|---|
| `just switch` | Build and activate the host configuration |
| `just build` | Build the activation package without changing the home |
| `just generations` | Show Home Manager generations |
| `just update` | Run `nix flake update` |
| `just show` | Display flake outputs |
| `just test` | Run the test suite in the development shell |

Use `nix build` or `nix run .#home-manager` when selecting a target explicitly. CI builds the Linux activation package and platform-specific pull-request configurations, then runs fresh-home activation and smoke checks.

Each switch retains the current and previous Home Manager generations. The user profile also keeps its pre-switch version, so an intermediate package removal does not consume the rollback slot. The weekly Nix job reclaims unreferenced store paths; `nix store gc` performs an earlier local cleanup.

## Configuration Boundaries

`home.nix` imports each app module automatically. Declaratively managed state includes packages, zsh, launch agents, macOS app placement, Nix cache settings, and selected Codex, Claude Code, Pi, Vicinae, and Chrome settings. Agent rules, hooks, MCP server lists, and authored skills belong to [dotai](https://github.com/NoSugarCoffee/dotai), not this repository.

Some state remains intentionally writable or machine-local:

- Git identity is supplied by a local `~/.gitconfig-local` include rather than the repository.
- Codex and Claude Code settings are seeded and selectively merged, so user changes outside managed keys survive.
- asdf installs Go, Node, Java, and Maven into `~/.asdf`; activation retries these best-effort and exposes the shims on PATH.
- On macOS, app bundles with system extensions are copied to `/Applications`; other bundles go to `~/Applications/Home Manager Apps`. Tailscale, OBS, and similar bundles can require relaunch or reboot after replacement.
- Chrome external extensions are seeded to profiles but each profile controls whether they are enabled or removed.

See the source-level activation logic in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) and the app modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps).
