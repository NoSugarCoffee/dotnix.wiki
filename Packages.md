## Managed Package Categories

The `apps/` modules assemble the user environment. The [managed package table](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#managed-packages) is the user-facing inventory; modules are imported automatically by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

| Category | Examples | Availability |
|---|---|---|
| AI agents | Codex, Claude Code, Pi, APM, ccstatusline, Orca, Grok Bot, Agent Access | Mostly cross-platform; availability is filtered by the selected system |
| Terminal and editors | Kitty, Zellij, zoxide, ripgrep, Cursor, IntelliJ IDEA, Pulsar | Core tools are shared; Pulsar is macOS-only |
| Development | Git, GitHub/GitLab CLI, Docker client, asdf, pnpm, Python, Rust, Ruby, Just, Android SDK | Colima and CocoaPods are macOS-only |
| Network and desktop | Clash Verge Rev, Tailscale, Chrome, OBS, macshot, Albert, Maccy, Cida, DigUp | Many are macOS-only; Linux receives the Tailscale CLI and daemon package |

Modules use `lib.optional` and platform predicates when a package is absent on a target. This lets one Home Manager graph cover all three systems without creating derivations for unsupported platform gaps.

macOS application placement is centralized in the `copyApps` activation in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Ordinary bundles go to `~/Applications/Home Manager Apps`; bundles containing system extensions go to `/Applications`, where macOS can activate them. Ownership is tracked with a Home Manager sentinel.
