dotnix organizes managed software as one Home Manager module per directory under `apps/`. The README groups the resulting packages by purpose:

| Category | Cross-platform examples | Platform-specific examples |
|---|---|---|
| AI | Codex, Claude Code, Pi, APM, Orca, Paperclip | ChatGPT on macOS |
| Terminal | Kitty, Zellij, Zoxide, Yazi, ripgrep | — |
| Development | Git, GitHub CLI, Docker client, asdf, Python, Ruby, Android SDK | Colima and CocoaPods on macOS |
| Editors | IntelliJ IDEA, Cursor | JetBrains Air and Pulsar on macOS |
| Network and screen | Clash Verge Rev, OBS Studio | Tailscale and MacShot on macOS |
| Utilities | — | Albert, Maccy, Cida, DigUp on macOS; CopyQ on Linux |

Platform-specific modules use Home Manager conditions and optional package attributes. The `ripgrep` module puts `rg` on the user PATH. macOS modules also configure launchd agents and application handling where needed.

#### External Package Sources

Packages are intentionally split by origin:

- **nixpkgs:** the default source for ordinary packages, pinned to 26.05.
- **llm-agents:** prebuilt AI-agent packages selected by `llmAgentsPackages` in `flake.nix`. Missing system attributes are skipped; Intel macOS has no llm-agents packages.
- **NoSugarCoffee/nur-packages:** exposed as `pkgs.nosugarcoffee` for packages nixpkgs lacks or ships only for Linux, including macOS repacks. Its overlay builds unsupported Intel packages against the repository's 26.05 pin.

The README-managed package table is the user-facing inventory; the app modules are the source of activation and configuration details.
