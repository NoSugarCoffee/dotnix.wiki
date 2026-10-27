## Managed package categories

Home Manager modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) add the user’s tools and configuration. The README’s managed-package table is the authoritative overview.

| Category | Examples | Availability |
|---|---|---|
| AI and coding | Codex, Claude Code, Pi, APM, ccstatusline, Claude Desktop | Mostly cross-platform; some upstream packages omit Intel macOS. |
| Terminal and editors | Kitty, Zellij, Yazi, ripgrep, Cursor, IntelliJ IDEA | Cross-platform with platform-specific app variants. |
| Development | Git, GitHub CLI, Docker client, asdf, pnpm, Python, Ruby, Android SDK | Colima and CocoaPods are macOS-only. |
| Network and desktop | Clash Verge Rev, Tailscale, OBS, browsers, launchers | Many GUI apps are macOS-only; Tailscale differs between macOS and Linux. |

Modules may also manage shell aliases, environment variables, launchd/systemd jobs, activation scripts, and application files. `home.nix` discovers app directories automatically, so adding a module directory adds it to the configuration.

Platform filters keep unsupported packages out of a target. On macOS, Home Manager copies app bundles into the appropriate Applications directory; bundles containing system extensions are routed to `/Applications` so macOS can activate them.
