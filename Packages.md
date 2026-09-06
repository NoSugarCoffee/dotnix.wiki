The package set is declared in `home/home.nix`. Most CLI tools are shared; GUI applications and platform-specific software are selected conditionally.

## Package Groups

- **Agent tooling:** Codex, Claude Code, Claude session registry, ccstatusline, APM, agent-access, Bitwarden CLI, and Python with pip/IPython.
- **Shell and terminal:** asdf, zsh completions, kitty, zellij, zoxide, and just.
- **Development:** git, GitHub CLI, GitLab CLI, IntelliJ IDEA Ultimate, and Cursor.
- **Runtimes:** asdf-managed Go, Node.js, Maven, and pinned Temurin Java; Python comes from nixpkgs.
- **Linux:** CopyQ, Clash Verge Rev, OBS Studio, and Linux Claude Desktop when available.
- **macOS:** Chrome, Clash Verge Rev, Maccy, Claude Desktop, Macshot, Pulsar, Albert, Scroll Reverser, Ping Island, OBS Studio, and JetBrains Air.

macOS applications are generally repacked from official DMGs or release archives. See [[Local Packages]] for derivations and caveats. The source list is in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
