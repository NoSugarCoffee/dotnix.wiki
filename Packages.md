## Managed Software

App directories under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) contribute packages and, where needed, dotfiles, launch agents, activation hooks, or skills. The README’s managed-packages table is the concise inventory.

The cross-platform set includes terminal tools (kitty, zellij, zoxide, yazi, ripgrep), development tools (Git, GitHub CLI, asdf, Python, Rust, Ruby, Android SDK, just), agent tools (Codex, Claude Code, Pi, APM, CUA Driver), networking tools, OBS, and 1Password CLI. macOS adds GUI applications such as JetBrains Air, Pulsar, Chrome, Tailscale, Cida, DigUp, Qingjian, and 1Password; Linux adds CopyQ.

Platform conditions are expressed in modules with `lib.optional`, `pkgs.stdenv.isDarwin`, or system-specific Home Manager options. macOS application bundles normally land in `~/Applications/Home Manager Apps`. Bundles with system extensions and path-sensitive apps such as 1Password are copied to `/Applications` and tracked with a `home-manager.copied` bundle marker.

Agent packages can also link their bundled skills into the agent-specific directories. For example, CUA Driver links to both `~/.claude/skills/cua-driver` and `~/.agents/skills/cua-driver`; the CUA module registers no MCP server.
