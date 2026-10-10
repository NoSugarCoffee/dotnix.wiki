Home Manager's package list is declared in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). It combines cross-platform tools, packages provided by flake overlays, filtered Darwin/Linux applications, and the prebuilt agents passed from llm-agents.nix.

## Package Categories

| Category | Examples | Availability |
|---|---|---|
| AI and agents | Codex, Claude Code, Pi, agent-access, Bitwarden CLI, APM, ccstatusline, Claude Desktop, Grok Bot, Orca, Paperclip | Shared base plus system-provided agent packages |
| Terminal and development | Kitty, Zellij, Git, GitHub CLI, Docker client, Compose, Just, Python, pnpm, asdf | Mostly both systems |
| Editors | IntelliJ IDEA, Cursor | Both; JetBrains Air and Pulsar are macOS-only |
| Desktop and media | Chrome, Colima, OBS, ChatGPT, Cida, Albert, Ego Lite, Maccy | Mostly macOS, filtered by platform |
| Network and utilities | Clash Verge Rev, zoxide, yazi, CopyQ, Scroll Reverser | Platform-specific where required |

llm-agents.nix is intentionally not forced to follow this flake's nixpkgs revision. Its packages are built against their own pin and are included only when the current system exports the requested attribute. This allows missing platform packages to be skipped without local replacement derivations.

## Runtime Tooling

Activation installs or refreshes asdf-managed Go 1.27.1, Node 26.7.0, Java Temurin JRE 26.0.2+10, an additional Temurin 21 LTS JDK, and Maven 3.9.16. The Lark CLI is installed into the same pinned Node tree. Python is taken prebuilt from nixpkgs rather than compiled by asdf.

Pi extensions are installed imperatively because they live in the user's Pi profile rather than the Nix store. The managed set includes computer-use, browser-native, A2A, Kiro provider, and auto-name extensions; obsolete sources are removed only after all desired extensions are present.

See [[Local Packages]] for the repository-owned derivations.
