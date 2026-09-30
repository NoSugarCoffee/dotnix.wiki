The shared package set in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) covers agent tooling, terminals, version control, containers, runtimes, editors, browsers, and desktop utilities. It includes Codex, Claude Code, Pi, APM, agent-access, Bitwarden CLI, asdf, Git, GitHub CLI, Docker client/Compose, Just, Python with pip and IPython, IntelliJ IDEA, and Cursor.

Platform selection adds Linux or macOS applications conditionally:

| Category | Linux | macOS |
| --- | --- | --- |
| Desktop and agent apps | CopyQ, Linux Claude Desktop, Linux package variants | Claude Desktop, Albert, Pulsar, OBS, JetBrains Air, Ego Lite |
| Networking and media | nixpkgs packages | Clash Verge Rev, OBS |
| AI and utilities | Shared agent tools | Cida and Orca on Darwin |

The overlay also exposes local packages and selected unstable packages. Paperclip is included only on systems supported by `llm-agents.nix`; the Linux Claude Desktop flake is included only when it provides the current system.

Codex and Claude settings use a deliberate boundary: declared model, approval, sandbox, proxy, and selected UI settings are synchronized, while trust decisions, plugins, hooks, and other writable settings remain machine-owned. Go, Node, Java, and Maven are installed through asdf activation; Python comes from nixpkgs.
