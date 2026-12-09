## Applying and inspecting the configuration

The normal workflow is:

```mermaid
flowchart LR
  Edit[Edit Nix or app config] --> Test[just test]
  Test --> Build[just build]
  Build --> Switch[just switch]
  Switch --> Inspect[just generations or just show]
```

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the target from `$USER`, CPU architecture, and operating system. `just build` evaluates the selected Home Manager activation package without changing the live profile. `just switch` applies it. `just generations` lists rollback points, while `just show` displays the flake outputs.

| Recipe | Purpose |
|---|---|
| `just switch` | Apply the current account's platform configuration. |
| `just build` | Build the activation package without applying it. |
| `just generations` | List Home Manager generations. |
| `just show` | Show available flake outputs. |
| `just update` | Update all flake inputs and the lock file. |
| `just test` | Run the Python test suite with CI-compatible tools. |
| `just nix-proxy` | Configure the macOS Nix daemon to use the proxy; requires `sudo`. |

For a new macOS machine, use [`scripts/bootstrap-macos.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh), which installs Nix when needed, selects the matching Darwin target, and performs the first switch. Existing Nix installations can use the platform-specific `nix run .#home-manager -- switch --flake ...` commands in [[Getting Started]].

## Configuration Boundaries

`home.nix` imports every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) and manages shared packages, session variables, zsh, proxy values, app settings, launch agents, and activation hooks. App-specific configuration stays beside its module; for example, Kitty and Zellij are configured in [`apps/kitty/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/kitty/default.nix) and [`apps/zellij/config.kdl`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/zellij/config.kdl).

- Kitty chooses Catppuccin Latte for light appearance and Mocha for dark or unspecified appearance. It exposes socket-only remote control at `/tmp/kitty-remote-control` and maps macOS Option to Alt for Zellij bindings.
- Zellij clears built-in defaults, keeps Alt navigation and Super-tab bindings, and follows Kitty's light/dark theme through its configured theme files.
- Claude Code receives proxy variables, agent-team support, a rolling Opus model, automatic theme selection, fullscreen TUI, remote control at startup, and a `ccstatusline` command. Its widget layout remains machine-owned.
- Codex and Claude settings are seeded and merged so only declared managed keys are reset. Git identity, checkout-specific includes, and local shell additions remain machine-owned; see the [repository guidance](https://github.com/NoSugarCoffee/dotnix/blob/main/AGENTS.md).
- asdf installs pinned language runtimes during activation, while Python is supplied by nixpkgs. Docker's macOS VM and Tailscale's Linux daemon remain host-level services.

On macOS, Home Manager copies ordinary app bundles into `~/Applications/Home Manager Apps`. Bundles containing system extensions are routed to `/Applications`, using ownership sentinels so unmanaged applications are left alone.
