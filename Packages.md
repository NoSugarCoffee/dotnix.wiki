## Managed Categories

Application modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) declare package installation and related settings. The README is the authoritative managed-package table. Broad categories include:

| Category | Examples | Platform notes |
|---|---|---|
| AI and agent tools | Codex, Claude Code, Pi, Claude Desktop, Cursor Agent, Orca, CUA Driver | Agent packages are filtered by the systems supplied upstream |
| Terminal and editors | Kitty, Zellij, ripgrep, zoxide, Cursor, IntelliJ IDEA | Mostly cross-platform; Pulsar is macOS-only |
| Development | Git, GitHub CLI, Docker client, asdf, pnpm, Python, Rust, Android SDK | Colima supplies the macOS Docker VM; Linux uses the host daemon |
| Desktop and browsers | Chrome, Ego Lite, OBS, Vicinae, Maccy | Several are macOS-only or Apple Silicon-only |
| Network and utility tools | Clash Verge, Tailscale, inetutils, Cida, DigUp | Tailscale uses the standalone app on macOS and daemon packages on Linux |

Vicinae is the Apple Silicon launcher replacing Albert. Its module installs managed shortcuts and provider settings, including the `gg` Google Search script, browser integration, and an OpenRouter-backed AI provider. Chrome installs the Vicinae browser extension alongside the other configured external extensions.

## External Package Sources

Packages not available in the selected nixpkgs set are supplied through the two overlay namespaces described on [[External Package Sources]]. Application modules use optional attributes so unsupported systems remain evaluable.
