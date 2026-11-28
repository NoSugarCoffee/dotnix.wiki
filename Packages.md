## Managed Package Categories

Each directory in [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. `home.nix` imports all app directories automatically, and each module contributes packages, configuration files, launch agents, or activation steps.

The README maintains the user-facing package matrix. Broad categories are:

| Category | Examples | Availability |
|---|---|---|
| AI agents | Codex, Claude Code, Claude Desktop, Pi, APM, Orca, ccstatusline, agent-access | Mostly cross-platform; availability follows each package source. |
| Terminal and shell | Kitty, Zellij, zoxide, ripgrep, zsh completions | Cross-platform. |
| Development | Git, GitHub/GitLab CLIs, Docker client, asdf, pnpm, Python, Rust, Ruby, Just, Android SDK | Mostly cross-platform; Colima and CocoaPods are macOS-only. |
| Desktop applications | Cursor, IntelliJ IDEA, Chrome, OBS, Clash Verge, Tailscale | Platform-specific bundles are selected by module conditions. |
| Utilities | Maccy, Albert, CopyQ, Scroll Reverser, Cida, DigUp | Split between macOS and Linux. |

Modules use `lib.optional` or `lib.optionals` when a package is only present on a platform or only exists in an external package set. This keeps the same Home Manager graph portable across all targets.

Application settings are kept beside their module. Examples include Zellij’s KDL configuration, Codex’s managed TOML keys, Claude Code settings, and Clash Verge’s YAML merge configuration. See [[Operations|Operations#Configuration-Boundaries]] for the writable-settings boundary.

## Platform Selection

The flake passes the selected `pkgs` set to every module. Darwin-specific modules may add GUI bundles or launchd agents; Linux-specific behavior may install a CLI and rely on a host system service. macOS app copying and signing are centralized in `home.nix`, rather than repeated in individual modules.
