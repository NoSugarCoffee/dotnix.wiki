## Managed Package Categories

Each directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The package inventory is summarized in the README and grouped as follows:

| Category | Examples | Platform behavior |
|---|---|---|
| AI and agents | Codex, Claude Code, Pi, APM, Orca, Paperclip, CUA Driver | Mostly shared; agent availability follows upstream system builds. |
| Terminal and development | Kitty, Zellij, Git, GitHub CLI, asdf, Rust, Android SDK, Just | Shared tools, with Colima and CocoaPods on macOS. |
| Desktop and browsers | Chrome, JetBrains Air, Pulsar, Ego Lite, OBS, macshot | Primarily macOS; Intel omissions are filtered by package availability. |
| Network and utilities | Clash Verge, Tailscale, inetutils, 1Password, Cida, DigUp | Tailscale uses an app on macOS and a CLI/host daemon on Linux. |

Modules use `lib.optional` and platform predicates so unsupported packages do not enter a build. macOS app bundles are copied by the shared activation in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix); bundles with system extensions are routed to `/Applications`, while ordinary apps use `~/Applications/Home Manager Apps`.

Bundled agent skills are linked by the owning app module. dotnix manages programs, settings, and shipped skills; authored agent instructions, hooks, and MCP registrations belong to dotai.
