The package set is declared in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). Common tools include Codex, Claude Code, the session registry, asdf, Git, GitHub and GitLab CLIs, Python with pip/IPython, IDEs, Cursor, just, translation tooling, and terminal applications.

Linux-only additions include CopyQ, Clash Verge Rev, and OBS Studio. macOS-only additions include Chrome, Maccy, the Claude Desktop repack, MacShot, Pulsar, Albert, Scroll Reverser, Ping Island, OBS Studio, and JetBrains Air. Several packages are local repacks because the upstream application or platform build is unavailable in stable nixpkgs.

The [flake overlay](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) also imports `macshot` and `code-cursor` from nixpkgs-unstable. See [[Local Packages|Packages#Local-Packages]] for derivations maintained in this repository.

## Local Packages

Local derivations are exposed through `localPackagesOverlay` and can then be referenced as normal `pkgs` attributes. They cover platform repacks and repository-specific utilities, including `clash-verge-rev-darwin`, `claude-desktop-darwin`, `jetbrains-air-darwin`, `pulsar-darwin`, `ping-island-darwin`, `obs-studio-darwin`, `albert-darwin`, `claude-session-registry`, `translate-selection`, and `apm`.

Each package is defined under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs).
