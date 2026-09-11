## Package groups

`home/home.nix` installs a common package set on all supported systems:

- Coding agents and support: Codex, Claude Code, Claude session registry, ccstatusline, Pi, APM, agent-access, and Bitwarden CLI.
- Shell and development: asdf, pnpm, Git, GitHub CLI, GitLab CLI, Python with pip/IPython, Just, nix-zsh-completions, IntelliJ IDEA, and Cursor.
- Containers and utilities: Docker client, Docker Compose, and translate-selection.

The configuration writes Codex settings with `gpt-5-codex`, `on-request` approvals, workspace-write sandboxing, and Cursor as the file opener. Docker Compose is also linked into `~/.docker/cli-plugins`.

## Platform-specific packages

Linux adds CopyQ, nixpkgs Clash Verge Rev, and nixpkgs OBS. macOS adds Google Chrome, the local Clash Verge Rev, Maccy, Claude Desktop, macshot, Pulsar, Albert, Scroll Reverser, Ping Island, OBS, JetBrains Air, Ego Lite, PI-Desktop, and Colima. macOS launchd agents start Albert, Scroll Reverser, Ping Island, and Colima at login.

Python comes from nixpkgs. Go, Node, Java, and Maven are installed or updated by a best-effort activation step through asdf, with versions declared in `home/home.nix`; project `.tool-versions` files can override them.

## Overlay sources

The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes local derivations and selected unstable packages. It uses unstable for Albert, `macshot`, and Cursor, and repairs Scroll Reverser’s macOS bundle by removing AppleDouble sidecars. See [[Local Packages]] for the local derivations.
