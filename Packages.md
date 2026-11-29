## Managed Package Categories

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The README groups the resulting package set into:

| Category | Examples |
|---|---|
| AI and agent tools | Codex, Claude Code, Pi, APM, Orca, CUA Driver, Bitwarden CLI |
| Terminal | Kitty, Zellij, Zoxide, Ripgrep, Nix completions |
| Development | Git, GitHub CLI, Docker, asdf, pnpm, Python, Rust, Ruby, Just, Android SDK |
| Editors and browsers | IntelliJ IDEA, Cursor, Pulsar, Chrome, Ego Lite |
| Network and utilities | Clash Verge, Tailscale, telnet tools, Albert, Maccy, CopyQ |
| Screen tools | OBS Studio and macOS-only MacShot |

Most CLI tools are shared across systems. GUI applications, Colima, CocoaPods, and macOS utilities are Darwin-specific; Linux-only behavior is provided where a module or system service requires it. External derivations are described in [[External Package Sources]].

Package availability is conditional: modules use optional attributes and the flake filters external packages by target, so an unsupported package does not make another platform fail evaluation.
