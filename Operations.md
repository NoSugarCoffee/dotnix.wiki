## Routine Commands

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the Home Manager target from the configured username, host architecture, and operating system.

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current Home Manager configuration. |
| `just build` | Build the activation package without changing the running profile. |
| `just generations` | List Home Manager generations. |
| `just show` | Inspect flake outputs. |
| `just update` | Update flake inputs and the lock file. |
| `just test` | Run repository tests in the development shell. |
| `just nix-proxy` | Configure macOS Nix daemon proxy routing; requires sudo. |

Use `nix run .#home-manager -- switch --flake ...` for the first switch before `just` is available. CI separately evaluates Linux and macOS activation packages and runs lint/tests.

## Configuration Boundaries

The repository owns reproducible program installation and declared settings. App modules live under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps); shared activation and macOS app placement live in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

- **Shell and runtimes:** zsh, PATH additions, proxy variables, asdf, and pinned Go/Node/Java/Maven activation are managed declaratively.
- **Agent settings:** Codex and Claude Code settings are seeded and merged so managed keys follow the repository while writable user state remains available. Claude uses the rolling `opus` alias, fullscreen UI, remote control at startup, agent teams, and denies `.env` reads.
- **Appearance:** Kitty selects Catppuccin Latte or Mocha from the macOS light/dark appearance. Zellij selects matching `theme_light`/`theme_dark` values, and Claude Code uses `theme = "auto"`, keeping terminal and Claude surfaces readable when appearance changes.
- **Application behavior:** Kitty maps macOS Option to Alt and exposes a socket-only remote-control socket so exact windows can be targeted. Zellij uses compatible Alt/Super bindings and is started explicitly in Kitty rather than as Kitty's shell.
- **Machine-local state:** Git identity, ccstatusline layout, selected Claude state, Chrome profile choices, and user secrets remain outside the declarative files. Platform services such as Linux `tailscaled` are host-managed.
