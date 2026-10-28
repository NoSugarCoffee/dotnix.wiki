## Managed Package Categories

Each directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The inventory covers AI agents, terminal tools, editors, development tools, browsers, screen recording, networking, and desktop utilities.

| Scope | Examples |
|---|---|
| Cross-platform | Codex, Claude Code, Pi, agent-access, Kitty, Zellij, Git, Docker client, asdf, Python, Ruby, Rust, Just, Android SDK, Lark CLI, Clash Verge Rev, inetutils, OBS Studio |
| macOS | Colima, CocoaPods, JetBrains Air, Pulsar, Chrome, Ego Lite, MacShot, Maccy, Cida, DigUp, Scroll Reverser, Tailscale app |
| Linux | CopyQ and the Linux Tailscale CLI/daemon integration |

Rust is provided directly by nixpkgs (`rustc`, `cargo`, `rust-analyzer`, `clippy`, and `rustfmt`) with `RUST_SRC_PATH` set to nixpkgs’ standard-library source. `inetutils` supplies `telnet` and related network tools on both Linux and macOS.
