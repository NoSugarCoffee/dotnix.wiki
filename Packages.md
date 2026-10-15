The [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) tree is the package inventory and module boundary. Each directory is imported automatically by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Most modules add a nixpkgs package directly; modules use platform filters when a package is only available on one target.

## Categories

| Category | Cross-platform examples | macOS-only examples | Linux-only examples |
|---|---|---|---|
| AI | Codex, Claude Code, Pi, agent-access, Bitwarden CLI | ChatGPT | — |
| Terminal | Kitty, Zellij, Yazi, zoxide | — | — |
| Editors | IntelliJ IDEA, Cursor | JetBrains Air, Pulsar | — |
| Development | Git, GitHub/GitLab CLI, Docker client, asdf, pnpm, Python, Just, Android SDK | Colima | — |
| Desktop | OBS Studio, Clash Verge Rev | Chrome, Ego Lite, macshot, Maccy, Albert, Cida | CopyQ |
| Network | — | Tailscale app and CLI | Tailscale CLI and daemon |

The complete user-facing inventory and links are maintained in [`README.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md). AI packages supplied by `llm-agents.nix` are selected by attribute name and skipped automatically when a target does not provide them.

## Platform behavior

macOS application bundles are copied to a writable Home Manager Applications directory. Bundles containing `Contents/Library/SystemExtensions` are copied to `/Applications`; this currently matters for Tailscale and OBS-related system extensions. macOS packages that are ad-hoc signed can be re-signed during activation to preserve privacy grants across rebuilds.

The Android SDK is installed from nixpkgs and exposed through `ANDROID_HOME` and `ANDROID_SDK_ROOT`. Activation links it at the conventional platform path and moves an unmanaged existing directory aside with a timestamp rather than overwriting it.

## Local Packages

Packages absent or unsuitable in the selected nixpkgs are defined beside their module and connected through the overlay in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). See [[Local Packages]] for the derivation and pin details.
