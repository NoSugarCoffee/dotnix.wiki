## Managed package categories

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The modules cover AI agents, terminal tools, editors, development runtimes, browsers, screen capture, chat, networking, and desktop utilities.

The README’s managed-package table is the authoritative compact inventory. Cross-platform examples include Kitty, Zellij, Git, Python, Rust, Android SDK command-line tools, Codex, Pi, and network utilities. macOS adds GUI apps such as Chrome, Colima, Tailscale, Cida, and Doubao input method; Linux provides host-oriented utilities such as CopyQ. Discord is available except on ARM Linux. The Android SDK no longer installs an emulator or system image.

Modules use platform predicates and optional attributes so packages unavailable for a target are skipped rather than locally reimplemented. Settings that need activation-time work—such as Pi extensions, asdf runtimes, app copying, and managed agent files—are declared beside the relevant module.

## External Package Sources

| Source | Role | Availability and cache |
|---|---|---|
| `llm-agents` | Prebuilt AI-agent packages selected by `llmAgentsPackages` in `flake.nix`; Pi is selected separately. | Packages vary by system; builds are served by `cache.numtide.com`. |
| `nur-packages` | `pkgs.nosugarcoffee` packages missing from nixpkgs, especially macOS repacks. | Prebuilt for supported systems at `nosugarcoffee.cachix.org`; Intel macOS falls back to an overlay built against 26.05. |
| nixpkgs-unstable | Selected newer packages such as macshot and code-cursor on non-Intel systems. | Imported only where evaluation is supported. |

New package definitions belong in the external package repository, not this one. This repository wires them through the flake overlay and optional module attributes.
