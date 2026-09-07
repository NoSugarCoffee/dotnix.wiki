The local overlay packages are defined under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) and exposed from [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

| Package | Purpose and provenance | Platform |
| --- | --- | --- |
| agent-access | Bitwarden credential broker; official prebuilt release | Unix |
| apm | Agent package manager; official prebuilt release | Unix |
| ccstatusline | Prebuilt npm status-line formatter | Unix |
| claude-session-registry | Records and restores Claude Code sessions in zellij and kitty | Unix |
| translate-selection | Shell translation helper integrated with kitty hotkeys | Unix |
| albert-darwin | Albert app repack from upstream artifact | macOS |
| clash-verge-rev-darwin | Clash Verge repack from the official DMG | macOS |
| claude-desktop-darwin | Claude Desktop repack from the official DMG | macOS |
| jetbrains-air-darwin | JetBrains Air preview DMG repack | macOS |
| obs-studio-darwin | OBS DMG repack; its virtual-camera extension needs special handling | macOS |
| ping-island-darwin | Personal Ping Island fork with zellij support | macOS |
| pulsar-darwin | Pulsar prebuilt archive repack | macOS |
| pi-coding-agent | Version 0.85.1 prebuilt npm package with repaired dependency integrity metadata | Unix |

The pi derivation keeps the published `dist/` files, installs runtime dependencies with `buildNpmPackage`, and patches the published shrinkwrap so Nix can fetch sibling workspace tarballs. The package is not compiled from a GitHub checkout and exposes `pi` as its main program.

Most Darwin packages repack upstream GUI artifacts because an equivalent stable nixpkgs package is unavailable or unsuitable. The overlay also takes selected packages from nixpkgs-unstable and fixes Scroll Reverser’s AppleDouble files during post-fixup.
