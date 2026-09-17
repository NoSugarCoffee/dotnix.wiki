## Package Sources

`home/home.nix` installs a common CLI set on every supported platform, including Claude Code, Codex, the Pi coding agent, APM, agent-access, `ccstatusline`, Git tooling, Python, `just`, and `code-cursor`. Conditional lists add Linux desktop applications or macOS application repacks.

The flake overlay makes local derivations available as normal `pkgs` attributes. It also imports selected unstable packages where the stable channel lacks a suitable version or source layout. See [[Local Packages]] for the complete derivation inventory.

## Platform Selection

- **Cross-platform:** CLI tools, coding-agent tooling, translation, session registry, shell support, and development utilities.
- **Linux:** `copyq`, nixpkgs Clash Verge Rev, and nixpkgs OBS Studio, plus the Linux Claude Desktop input when available.
- **macOS:** Chrome, the Darwin Clash Verge Rev repack, Claude Desktop, MacShot, Pulsar, Albert, Scroll Reverser, Ping Island, OBS Studio, JetBrains Air, Ego Lite, PI-Desktop, Colima, and other Darwin-specific applications.

Platform checks use `pkgs.stdenv.isLinux` and `pkgs.stdenv.isDarwin`, so a Home Manager switch selects only packages valid for the target host.
