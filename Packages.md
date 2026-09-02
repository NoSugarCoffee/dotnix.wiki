The package set is declared in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). It covers AI tools, terminals and shells, editors, version control, language runtimes, browsers, launchers, clipboard tools, screenshots, input utilities, networking, and translation.

Most packages are cross-platform. Darwin-only entries include desktop applications such as Claude Desktop, JetBrains Air, Pulsar, Ping Island, Google Chrome, Albert, Maccy, MacShot, Scroll Reverser, and the local Clash Verge Rev build. Linux-specific alternatives include CopyQ and the Linux Claude Desktop package when available.

## Local Packages

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) adds local derivations through `localPackagesOverlay`. Definitions live under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs), including:

| Definition | Role |
| --- | --- |
| `claude-session-registry` | Records and restores Claude Code sessions |
| `translate-selection` | Translates selected text through a kitty shortcut |
| `apm` | Packages the agent package manager |
| Darwin application packages | Supplies or patches applications absent or outdated in stable nixpkgs |

The overlay also imports selected packages from nixpkgs-unstable, including Cursor and MacShot, and patches Scroll Reverser to remove AppleDouble sidecars that can invalidate macOS code signatures.
