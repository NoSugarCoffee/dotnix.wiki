## Managed Package Categories

App directories under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) are Home Manager modules. They add packages from nixpkgs, optional packages from the overlay namespace, and selected tools from `llm-agents`.

| Category | Examples | Availability |
|---|---|---|
| Cross-platform | Git, kitty, zellij, ripgrep, Rust, Python, Android SDK, Codex, Pi, Tailscale CLI | Linux and macOS, subject to upstream package support |
| macOS-focused | Chrome, Cida, DigUp, Ego Lite, JetBrains Air, OBS, Pulsar, Tailscale GUI | Darwin; some are Apple Silicon-only |
| Linux-focused | CopyQ and the Linux Tailscale daemon integration | Linux |
| AI agents | Claude Code, Claude Desktop, APM, ccstatusline, Grok Bot, Orca, Paperclip | Filtered to systems shipped by `llm-agents` |

The exact managed-package table and platform caveats are maintained in [`README.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md). Modules use conditional package selection so a package missing on a target does not make the whole configuration fail.

macOS app bundles are copied during activation. Bundles containing system extensions go to `/Applications`; ordinary bundles go to `~/Applications/Home Manager Apps`. Modules can opt into the system folder for apps that inspect their own path, such as 1Password.
