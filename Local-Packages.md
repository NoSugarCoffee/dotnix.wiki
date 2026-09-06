Local derivations are exposed through the overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Most use fixed hashes and official release assets; they are installed as normal Home Manager packages.

| Package | Platform | Purpose and caveat |
| --- | --- | --- |
| `agent-access` | Linux, macOS | Bitwarden’s prebuilt `aac` credential broker; Linux binaries receive ELF patching. |
| `apm` | Linux, macOS | Microsoft Agent Package Manager prebuilt release. |
| `ccstatusline` | Unix | Node wrapper around the dependency-free npm bundle; its writable settings stay machine-local. |
| `claude-session-registry` | Unix | SessionStart/SessionEnd record and restore commands for Claude, zellij, and kitty. |
| `translate-selection` | Unix | Shell filter using translate-shell; reads stdin or clipboard and detects CJK direction. |
| `albert-darwin` | Apple Silicon macOS | Builds Albert from nixpkgs-unstable against Qt6 and signs the app bundle. |
| `clash-verge-rev-darwin` | macOS | Repackages the official architecture-specific DMG. |
| `claude-desktop-darwin` | macOS | Repackages Anthropic’s universal DMG; the upstream URL is unversioned but hash-pinned. |
| `jetbrains-air-darwin` | Apple Silicon macOS | Repackages the preview DMG; versions are short-lived upstream releases. |
| `obs-studio-darwin` | macOS | Copies the official DMG; the virtual camera extension cannot install from a store-linked app. |
| `ping-island-darwin` | Apple Silicon macOS | Repackages the project’s zellij-aware personal fork. |
| `pulsar-darwin` | Apple Silicon macOS | Repackages the official ARM zip and sets `PULSAR_PATH` for Home Manager’s app location. |

The derivations live under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs). Version bumps generally require updating both the upstream URL and its fixed hash.
