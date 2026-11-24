## Package Organization

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. A module may add packages, link configuration, define activation, or configure a launchd/systemd service. `home.nix` imports the app directories automatically, so adding an app does not require a central import list.

The README’s managed-package table groups the current environment into AI, terminal, editors, development, browsers, screen capture, networking, and utilities. Most command-line tools are cross-platform; GUI applications and services use platform conditions in their modules.

## Platform Selection

`flake.nix` evaluates `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Modules use package availability and platform predicates rather than forcing unsupported packages into a target. Examples include macOS-only GUI applications, Colima on macOS, and the Linux Tailscale daemon boundary.

macOS bundles are copied during activation. Ordinary bundles go to `~/Applications/Home Manager Apps`; bundles containing system extensions are routed to `/Applications` so macOS can activate them. The copy logic and ownership markers live in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

## Agent Tooling

The AI group includes Codex, Claude Code, Pi, Claude Desktop, APM, ccstatusline, Grok Bot, Orca, Paperclip, Agent Access, Bitwarden CLI, CUA Driver, and related settings where the selected system provides them. Pi is supplied by `llm-agents` when available; its activation installs the configured Pi extensions and applies managed settings.

Tools that ship capabilities with an installed program can link those bundled skills from the module. Agent instructions, hooks, and MCP server lists belong to the separate dotai boundary.
