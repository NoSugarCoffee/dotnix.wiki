## Package organization

`home/home.nix` installs a common CLI and desktop baseline, then adds platform-specific packages. The overlay supplies tools absent from stable nixpkgs, newer unstable versions, or platform-specific repacks.

| Category | Examples | Platform behavior |
|---|---|---|
| Agent tooling | Codex, Claude Code, Pi, APM, agent-access, Bitwarden CLI | Pi extensions activate imperatively; Claude Desktop comes from a Linux flake input or macOS repack |
| Shell and terminal | zsh, kitty, zellij, zoxide, yazi | Darwin zellij uses `pbcopy`; translation has a platform-specific kitty shortcut |
| Development | git, gh/glab, asdf, pnpm, Python, IntelliJ, Cursor | Activation installs language runtimes and Maven; Cursor comes from unstable |
| Containers/networking | Docker client, Compose, Clash Verge Rev | Colima provides the macOS VM; Linux uses nixpkgs services/packages |
| Desktop utilities | just, browsers, editors, launchers, clipboard, capture tools | Selection follows `stdenv.isLinux` and `stdenv.isDarwin` |

The full overlay inventory is documented in [[Local Packages]]. Home Manager owns links and configuration; activation handles asdf runtimes, the Lark CLI, and Pi extensions with warning-only failure behavior.
