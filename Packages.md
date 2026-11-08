## Managed Package Categories

Each directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The modules add packages, configure their files, and may provide activation scripts or platform-specific services. The complete user-facing inventory is maintained in the [README package table](https://github.com/NoSugarCoffee/dotnix#managed-packages).

- **AI and agent tools:** Codex, Claude Code and profiles, Claude Desktop, Pi, APM, ccstatusline, Paperclip, Orca, Agent Access, Bitwarden CLI, Grok Bot, CUA Driver, and Bitwarden Desktop.
- **Cross-platform tools:** Kitty, Zellij, Zoxide, Yazi, ripgrep, Git, GitHub and GitLab CLIs, Docker client, asdf, pnpm, Python, Rust, Ruby, Just, Android SDK, and Lark CLI.
- **macOS applications:** JetBrains Air, Pulsar, Google Chrome, Ego Lite, macshot, Colima, CocoaPods, Tailscale, 1Password, Albert, Maccy, Scroll Reverser, Cida, and DigUp.
- **Linux-specific applications:** CopyQ.
- **Shared networking and desktop tools:** Clash Verge Rev, inetutils, Tailscale, OBS Studio, and 1Password CLI.

Platform conditionals are evaluated in the flake and modules, so unavailable packages are omitted for systems that do not support them. Intel macOS has additional exclusions where upstream or overlay packages do not provide a build.

App bundles are copied by shared activation in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Bundles containing system extensions, and modules that explicitly require it, go to `/Applications`; other bundles go to `~/Applications/Home Manager Apps`.
