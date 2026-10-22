## Package Categories

The [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) modules add packages and may declare configuration, launch agents, or activation logic. The README contains the complete managed-package table.

| Category | Examples | Availability |
|---|---|---|
| AI and coding | Codex, Claude Code, Claude Desktop, pi, agent-access, and related agents | Mostly cross-platform; some agents omit Intel macOS. |
| Terminal and development | Kitty, zellij, zoxide, yazi, Git, CLIs, Docker client, asdf, language tools | Primarily cross-platform, with platform-specific behavior. |
| Editors and browsers | IntelliJ IDEA, Cursor, JetBrains Air, Pulsar, Chrome, ego-lite | Several macOS-only desktop applications. |
| Network and screen | Clash Verge Rev, Tailscale, OBS Studio, macshot | Availability varies by platform. |
| Utilities | Albert, Maccy, CopyQ, Scroll Reverser, cida, DigUp | Split between macOS and Linux. |

Modules use `lib.meta.availableOn` and optional attributes so unsupported packages do not enter a system configuration. macOS app bundles are copied during activation, with system-extension bundles routed to `/Applications`.

## External Package Sources

Packages absent from stable nixpkgs come from the providers in [[External Package Sources]]. This repository does not add local `package.nix` definitions for those packages.

## Clash Verge Routing

[`apps/clash-verge-rev/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/clash-verge-rev/default.nix) installs Clash Verge Rev where supported, links a managed global [`Merge.yaml`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/clash-verge-rev/Merge.yaml), and exports both lowercase and uppercase proxy variables.

The global rules keep Tailscale and selected Feishu/Lark domains direct, send the `cn` geosite direct, and route all remaining traffic through `PROXY`. The file is a read-only Nix-store link and is not editable from the Clash Verge GUI. The endpoint and `NO_PROXY` exclusions come from [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix).
