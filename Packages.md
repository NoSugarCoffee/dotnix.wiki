`home/home.nix` defines one cross-platform package set and appends Linux- or Darwin-specific packages with `lib.optionals`. The local overlay in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) supplies packages that are not in the selected nixpkgs release or need a local patch.

## Cross-platform tools

The common set includes Codex, Claude Code, the Claude session registry, ccstatusline, Pi, APM, Agent Access, Bitwarden CLI, asdf, Git, GitHub CLI, GitLab CLI, Just, zsh completions, translate-selection, Python with pip and IPython, IntelliJ IDEA, and Cursor. The Codex configuration is written to `~/.codex/config.toml` with `gpt-5-codex`, workspace-write sandboxing, and Cursor as the file opener.

Pi extensions are user-level installations rather than ordinary PATH packages. Activation checks `pi list` and installs `pi-computer-use`, `pi-agent-browser-native`, `remote-pi`, and `pi-a2a-adaptor` when absent.

## Platform packages

| Platform | Packages and behavior |
| --- | --- |
| Linux | CopyQ, Clash Verge Rev, OBS Studio, and the Linux Claude Desktop input when available |
| macOS | Chrome, Clash Verge Rev, Maccy, Claude Desktop, macshot, Pulsar, Albert, Scroll Reverser, Ping Island, OBS Studio, JetBrains Air, and ego-lite |

Several macOS applications are repacked from pinned official DMGs or ZIPs. Their version and hash are intentionally reviewed together when upstream releases change.

## Runtime and activation behavior

asdf activation tracks latest Go, Node, and Maven versions, pins a Temurin Java runtime, and installs a Java 21 toolchain alongside it. Python comes from nixpkgs. The activation is best-effort for network-dependent language installs, so a failed download warns without preventing the rest of the switch.

Claude settings merge managed proxy, permission, model, theme, TUI, remote-control, and status-line keys into the writable machine-local settings file while preserving hooks, plugins, and `/config` changes. Git identity and `~/.gitconfig` remain unmanaged. See [[Operations#Configuration-Boundaries]].
