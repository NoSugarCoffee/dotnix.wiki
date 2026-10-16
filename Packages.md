Package declarations are organized as one Home Manager module per directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps). The module list is discovered automatically by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

## Package categories

| Category | Examples | Selection |
|---|---|---|
| Cross-platform tools | Git, GitHub CLI, Python, Ruby, just, zsh, zellij, yazi | Installed by shared modules on supported targets |
| AI and agent tools | Codex, Claude Code, Pi, Claude Desktop, APM, Orca, Paperclip | Mostly supplied by nixpkgs, Pi, or `llm-agents.nix` |
| macOS applications | ChatGPT, Cursor, Cida, DigUp, OBS, Pulsar, JetBrains Air | Darwin-only modules or platform-filtered packages |
| Linux desktop tools | CopyQ and the Linux Tailscale package | Linux-specific modules |
| Development environments | Android SDK, asdf runtimes, Docker/Colima, CocoaPods | Conditional modules and activation hooks |

The maintained package list and platform split are documented in the [README table](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#managed-packages).

## Overlays and local derivations

The `localPackagesOverlay` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes local derivations for applications missing from stable nixpkgs or requiring a repack. Most local derivations fetch official release archives, preserve binary provenance, and use architecture-specific pins.

[[Local Packages]] lists the local `package.nix` implementations. Tools from `llm-agents.nix` are selected by attribute and platform; missing attributes are skipped automatically.

## Application placement

On Darwin, Home Manager copies application bundles after package installation. Normal applications go to `/Applications/Home Manager Apps`. Bundles containing a system extension go to `/Applications`, allowing macOS to activate extensions such as Tailscale VPN or OBS virtual camera support.
