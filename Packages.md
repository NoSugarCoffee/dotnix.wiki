## Managed package categories

The `apps/` tree is the package manifest: each directory is a Home Manager module, and `home.nix` imports the directories automatically. The current set covers:

| Category | Examples | Availability |
|---|---|---|
| AI and agent tools | Codex, Claude Code, Claude Desktop, Pi, APM, ccstatusline, Orca, Grok Bot, agent-access, cua-driver | Mostly cross-platform; some agent packages are unavailable on Intel macOS |
| Terminal and editors | Kitty, Zellij, zoxide, ripgrep, Cursor, IntelliJ IDEA, Pulsar | Pulsar is macOS-only; core terminal tools are cross-platform |
| Development | Git, GitHub/GitLab CLIs, Docker client, asdf, pnpm, Python, Rust, Ruby, Just, Android SDK | Colima and CocoaPods are macOS-only |
| Desktop and browsers | Google Chrome, ego-lite, Albert, Maccy, Scroll Reverser, CopyQ | Several utilities are platform-specific |
| Network and screen tools | Clash Verge Rev, Tailscale, telnet tools, OBS Studio, macshot | macshot is Apple Silicon/macOS-only; OBS is cross-platform |

The authoritative per-package list is the [managed-packages table in README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md). Package behavior is implemented in [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), not in a local package overlay.

## Platform selection

The flake selects `nixpkgs-darwin` for both macOS targets and regular `nixpkgs` for Linux. The overlay adds `nosugarcoffee` packages, selected unstable packages, and Intel fallbacks. Modules use conditional package lists and Home Manager platform options so unsupported packages are omitted instead of being fabricated locally.

On macOS, activation copies app bundles into `~/Applications/Home Manager Apps`. Bundles containing `Contents/Library/SystemExtensions` are routed to `/Applications` so macOS can activate their extensions. Linux modules may instead configure systemd user services; macOS modules use launchd.

See [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), and [[External Package Sources]].
