## Managed Package Categories

dotnix modules under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) add packages to `home.packages` or configure an application. The README is the authoritative managed-package table.

- **AI agents:** Codex, Claude Code and its profile wrapper, Claude Desktop, Pi, Antigravity CLI, APM, ccstatusline, Orca, Grok Bot, CUA Driver, and Bitwarden Agent Access. Availability is filtered by target system.
- **Terminal and development:** Kitty, Zellij, zoxide, ripgrep, Git, GitHub/GitLab CLI, Docker client, asdf runtimes, Python, Rust, Ruby, Just, Android SDK, and Lark CLI.
- **Applications:** Cursor, IntelliJ IDEA, Chrome, OBS, Tailscale, Clash Verge, and platform-specific desktop utilities.
- **Platform-specific tools:** Darwin-only apps include Colima, CocoaPods, macshot, Cida, DigUp, Albert, Maccy, Scroll Reverser, and other repacks; Linux-only differences mainly concern system services and available package attributes.

Home Manager handles settings and activation alongside packages. macOS application placement and ownership are centralized in `home.nix`, so modules do not create per-app placement workarounds.

See [[External Package Sources]] for packages supplied outside nixpkgs.
