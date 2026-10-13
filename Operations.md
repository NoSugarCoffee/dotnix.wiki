## Daily workflow

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current configuration name from the username, CPU architecture, and operating system. The normal loop is:

```sh
just update       # refresh flake.lock when desired
just show         # inspect outputs
just build        # evaluate and build the activation package
just switch       # activate the built configuration
just generations  # inspect rollback points
```

`just switch` invokes the Home Manager app from the flake and selects `.<username>-<arch>-<system>`. `just build` does not modify the live home.

## Activation behavior

`home.nix` imports every app directory, enables Home Manager, and on macOS copies application bundles into the configured writable directory. The copy activation uses checksums and store-path markers, removes stale bundles, and re-signs ad-hoc-signed apps with a local login-keychain identity when possible.

The app modules also configure launchd agents for Colima, Albert, Scroll Reverser, and Nix garbage collection, and install managed settings for Codex, Claude Code, and Pi.

Source: [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).

## Configuration Boundaries

| Area | Declarative ownership | Machine-local ownership |
|---|---|---|
| zsh | Shell program, aliases, completions, and session paths | `~/.zshrc-local` for personal additions |
| Git | Git and `git-open` packages | `~/.gitconfig` and per-checkout identity via `includeIf` |
| Codex and Claude Code | Only keys listed in `apps/codex/managed.toml` and `apps/claude-code/settings.nix`; files remain writable | Trust decisions, plugin toggles, and other unlisted settings |
| ccstatusline | Copyable schema example in its app directory | Live settings under `~/.config/ccstatusline` |
| asdf | Plugins, versions, shims path, and best-effort activation | Project-specific `.tool-versions` selections |
| macOS apps | Packages and copied bundle lifecycle | Privacy grants and the login keychain signing identity |

Python comes from nixpkgs; asdf manages Go, Node, Java, and Maven. Docker provides the client everywhere, while Colima supplies the macOS VM and starts through launchd.
