## Managed package categories

Each directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The managed set includes:

| Category | Examples | Platform behavior |
|---|---|---|
| AI agents | Codex, Claude Code, Pi, Cursor Agent, Orca, Antigravity CLI | Availability follows the upstream package set; Intel macOS has fewer agents |
| Terminal and editors | Kitty, Zellij, zoxide, ripgrep, Cursor, IntelliJ IDEA | Mostly cross-platform |
| Development | Git, GitHub CLI, Docker client, asdf, Python, Rust, Ruby, Android SDK | Colima and CocoaPods are macOS-specific |
| Desktop and browsers | Chrome, OBS Studio, Maccy, Albert, Cida, DigUp | App modules select the supported systems |
| Networking | Clash Verge Rev, Tailscale, inetutils | Tailscale is an app on macOS and daemon-capable on Linux |

The authoritative inventory and platform split are maintained in the [managed-packages table](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#-managed-packages). App modules can also link program-provided skill packs into agent directories.

## External Package Sources

See [[External Package Sources]] for cache and overlay behavior. Packages absent from nixpkgs are not vendored in this repository; they arrive through the flake inputs described there.
