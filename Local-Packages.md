The local overlay defines packages in [`pkgs/`](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) when nixpkgs does not provide the required build or when a pinned upstream binary needs repacking.

| Package | Platforms | Purpose and packaging notes |
| --- | --- | --- |
| `agent-access` | Linux and macOS | Bitwarden Agent Access CLI and SDK; official prebuilt release. |
| `albert-darwin` | Apple Silicon macOS | Albert launcher from unstable nixpkgs with the package layout patches require. |
| `apm` | Linux and macOS | Microsoft's Agent Package Manager; pinned official prebuilt release. |
| `ccstatusline` | Unix | Claude Code status-line formatter from a prebuilt npm release. |
| `clash-verge-rev-darwin` | macOS | Official Clash Meta GUI DMG repackaged per architecture. |
| `claude-desktop-darwin` | macOS | Official Claude Desktop DMG repackaged as an application bundle. |
| `claude-session-registry` | Unix | Installs Python record/restore commands that connect Claude sessions with zellij and kitty. |
| `ego-lite-darwin` | Apple Silicon and Intel macOS | Official ego lite DMG; exposes the bundled `ego-browser` helper on PATH. |
| `jetbrains-air-darwin` | Apple Silicon macOS | Official JetBrains Air preview DMG. |
| `obs-studio-darwin` | Apple Silicon and Intel macOS | Official OBS DMG; the macOS virtual-camera extension cannot install from a store path. |
| `pi-coding-agent` | Unix | Prebuilt Pi npm release with repaired sibling integrity metadata and installed production dependencies. |
| `ping-island-darwin` | Apple Silicon macOS | Personal Ping Island release with zellij support. |
| `pulsar-darwin` | Apple Silicon macOS | Official Pulsar ZIP, wrapped with `PULSAR_PATH` for Home Manager's application location. |
| `translate-selection` | Linux and macOS | Reads a terminal selection or clipboard and translates between Chinese and English. |

## Update model

Binary packages pin both upstream URLs and hashes. For an upstream release, update the version and hash together; packages using unversioned URLs rely on a hash mismatch to signal that the pin changed. The resulting applications are copied into the Nix store and linked into the user's Home Manager application directory.

The Pi package is different from the GUI repackages: it consumes the published npm tarball, repairs missing integrity fields in the published shrinkwrap, installs dependencies with `buildNpmPackage`, and keeps the shipped `dist/` without a build step.

See [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) for overlay registration and [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) for platform selection.
