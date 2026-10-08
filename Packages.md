## Managed Categories

[home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) installs shared AI, terminal, editor, development, and desktop tools. Platform-dependent entries use `lib.meta.availableOn`; macOS adds Chrome and Colima, while Linux receives compatible desktop packages such as CopyQ.

The external `llm-agents.nix` input supplies APM, ccstatusline, Claude Desktop, Orca, and Paperclip when available. The Pi overlay supplies `pi-coding-agent`. Cursor, Claude Code, Codex, and ChatGPT are selected from nixpkgs-unstable.

## Package selection

| Category | Examples |
|---|---|
| AI and agents | Codex, Claude Code, Pi, Agent Access, Bitwarden CLI, APM, Claude Desktop, Orca, Paperclip |
| Terminal and development | Kitty, Zellij, zoxide, yazi, Git, GitHub CLI, Docker client, asdf, pnpm, Python, Just |
| Editors | IntelliJ IDEA, Cursor, JetBrains Air, Pulsar |
| Desktop | OBS Studio, Clash Verge Rev, Chrome, Ego Lite, Albert, Cida, CopyQ |

## Local overlay

The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) adds repository packages under `pkgs/`, imports selected unstable packages, and repairs Darwin packaging details such as Scroll Reverser bundle sidecars. See [[Local-Packages]] for local derivations and caveats.
