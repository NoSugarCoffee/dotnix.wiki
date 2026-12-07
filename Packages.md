## Managed Package Categories

The modules under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) declare packages and their settings. The README’s managed-package table is the authoritative high-level inventory.

| Category | Examples | Availability |
|---|---|---|
| AI and agent tools | Codex, Claude Code, Pi, Antigravity CLI, APM, Orca, CUA driver | Mostly cross-platform; some agent packages omit Intel macOS. |
| Terminal and development | Kitty, Zellij, Git, GitHub CLI, Docker client, asdf, Rust, Android SDK, Just | Primarily cross-platform; Colima and CocoaPods are macOS-only. |
| Editors and browsers | IntelliJ IDEA, Cursor, Pulsar, Chrome, Ego Lite | Pulsar, Chrome, and Ego Lite are macOS-focused. |
| Network and screen tools | Clash Verge, Tailscale, OBS Studio, macshot | Platform-specific app and daemon behavior is selected by the module. |
| Utilities | Albert, Maccy, Scroll Reverser, Cida, DigUp, CopyQ | macOS and Linux subsets differ. |

Modules use conditional package lists and availability checks so a package missing on a target is omitted rather than replaced with a local derivation. Apps that need macOS system extensions are routed to `/Applications` during activation.
