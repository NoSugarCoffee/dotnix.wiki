[home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) installs common CLI tools including Codex, Claude Code, session registry tools, APM, agent-access, Bitwarden CLI, asdf, Git clients, `just`, Python with pip/IPython, IntelliJ, Cursor, and translation support.

## Package Groups

| Group | Examples | Platform behavior |
|---|---|---|
| AI and agents | Codex, Claude Code, APM, agent-access | Claude Desktop is selected per OS |
| Shell and development | zsh completions, kitty, zellij, asdf, Git | Common tools with platform-specific additions |
| Editors and browsers | IntelliJ, Cursor, Chrome, Pulsar, JetBrains Air | Chrome and several GUI apps are macOS-only |
| Desktop utilities | Albert, Maccy, CopyQ, Scroll Reverser, Ping Island | Login agents are enabled on macOS |
| Media and networking | OBS Studio, Clash Verge, macshot | Linux uses nixpkgs where available; macOS uses repacks |

## Configuration Files

The module force-writes `~/.codex/config.toml` with the configured model, workspace-write sandbox, Cursor opener, and network access. Claude settings are merged during activation: managed values are reset while hooks, plugins, and other machine-owned keys survive.

See [[Local Packages]] for derivation details.
