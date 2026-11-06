## Managed Package Categories

Application modules in [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) add packages conditionally for the selected platform. The README’s managed-package table is the user-facing inventory.

| Category | Examples | Platform behavior |
|---|---|---|
| AI and agent tooling | Codex, Claude Code, Pi, APM, Orca, Paperclip, CUA Driver | Mostly cross-platform; some packages are skipped on Intel macOS. |
| Terminal and development | Kitty, Zellij, Git, Docker client, asdf, Python, Rust, Ruby, Android SDK | Shared tools plus macOS-specific Colima and CocoaPods. |
| Desktop applications | Chrome, Cursor, OBS, Clash Verge, 1Password, HeyClicky | GUI bundles and utilities are selected by platform. |
| Network and system tools | Tailscale, inetutils, zoxide, ripgrep, yazi | Tailscale uses an app on macOS and CLI/daemon packages on Linux. |

Modules use `lib.optional` and platform checks so unsupported packages do not enter a system closure. GUI bundles are copied during Home Manager activation according to the macOS app-placement rules in [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

## External Package Sources

Packages absent from stable nixpkgs come from the dedicated inputs described in [[External Package Sources]]. AI-agent packages are selected by name in `llmAgentsPackages`; other missing packages are exposed under `pkgs.nosugarcoffee`.
