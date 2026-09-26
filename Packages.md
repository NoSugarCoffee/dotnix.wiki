## Managed Categories

`home/home.nix` installs cross-platform development and agent tools, terminals and shells, version-control clients, Docker client tooling, runtimes, Python with `pip` and `ipython`, and JetBrains IDEA. It also configures Codex, Claude Code, zsh, kitty, zellij, yazi, proxy variables, and asdf activation.

Linux adds CopyQ, Clash Verge Rev, and OBS Studio from nixpkgs. macOS adds Chrome, the local desktop-app repacks, launchers, input utilities, Colima, and the macOS package overrides. The flake overlay supplies local packages and selected unstable packages such as Cursor, Claude Code, Codex, MacShot, and Albert.

## Package Sources

Packages from nixpkgs are selected directly in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). Local derivations and overlay wiring are documented in [[Local Packages]] and implemented under [`pkgs/`](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs). Version pins for the flake inputs are recorded in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

The configuration separates reproducible package installation from machine-owned state: git identity, live ccstatusline settings, and selected Claude Code settings remain editable outside the store.
