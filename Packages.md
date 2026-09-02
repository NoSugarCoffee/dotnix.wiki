## Managed Package Groups

The shared package set in [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) includes developer tooling, terminals and shells, runtimes, editors, networking, clipboard utilities, and translation tools.

- Linux adds CopyQ, Clash Verge Rev, and OBS.
- macOS adds Chrome, Maccy, Claude Desktop, Macshot, Pulsar, Albert, Scroll Reverser, Ping Island, OBS, and JetBrains Air.
- Go, Node, Java, and Maven are installed through asdf activation; Python comes from nixpkgs with pip and IPython.

Codex configuration is written to `~/.codex/config.toml`, including `gpt-5-codex`, workspace-write, and Cursor as the file opener. Claude settings merge the declared portable subset while preserving machine-owned hooks and plugin settings.

## Local Packages

Local derivations are added by the flake overlay and consumed like nixpkgs packages. GUI packages generally unpack upstream DMGs or release archives into `Applications`; command-line integrations are wrapped or symlinked into `bin`.

The repository includes Darwin repackages for Clash Verge Rev, Claude Desktop, JetBrains Air, OBS, Ping Island, Pulsar, and Albert, plus cross-platform `apm`, `translate-selection`, and `claude-session-registry`. Versions and hashes are pinned in each package definition.
