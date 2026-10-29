## Package Categories

App modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) declare the managed environment. The README is the user-facing inventory; modules determine platform availability through Nix conditionals and package attributes.

| Category | Examples |
|---|---|
| AI and agents | Codex, Claude Code, Claude Desktop, Pi, APM, ccstatusline, Paperclip, Orca, agent-access, Bitwarden CLI, Grok Bot |
| Terminal | Kitty, Zellij, Zoxide, Yazi, ripgrep, Nix completions |
| Development | Git, GitHub and GitLab CLIs, Docker client, Colima, asdf, pnpm, Python, Rust, Ruby, Just, Android SDK, Lark CLI |
| Editors and browsers | IntelliJ IDEA, Cursor, JetBrains Air, Pulsar, Google Chrome, Ego Lite |
| Network and screen | Clash Verge, inetutils, Tailscale, OBS Studio |
| Utilities | Albert, Maccy, Scroll Reverser, Cida, DigUp, Qingjian, and platform-specific clipboard tools |

Cross-platform modules are available on Linux and macOS when their package supports the target. Colima, macOS utilities, and the Qingjian input method are macOS-only; CopyQ is Linux-only. Tailscale uses the standalone app on macOS and CLI plus daemon on Linux.

The macOS activation also copies app bundles, places system-extension bundles in `/Applications`, and preserves selected accessibility or recording grants by locally signing ad-hoc bundles when a login keychain is available.
