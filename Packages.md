## Package Model

`home/home.nix` installs a shared baseline and adds platform-specific packages with `lib.optionals`. The package set is assembled from nixpkgs, selected unstable attributes, the `pi.nix` overlay, and local packages from `pkgs/`.

| Category | Examples | Availability |
|---|---|---|
| Agent and development tools | Codex, Claude Code, Pi, APM, agent-access, Bitwarden CLI, GitHub CLI, Cursor, IntelliJ IDEA | Shared unless the source package is platform-specific |
| Shell and productivity | Kitty, Zellij, zoxide, Yazi, Just, Git, pnpm, Python with pip and IPython | Shared |
| Runtime tools | asdf, Go, Node.js, Java/Temurin, Maven, and the Lark CLI installed during activation | Managed by activation; versions are declared in `home/home.nix` |
| Linux additions | CopyQ, nixpkgs Clash Verge Rev, OBS Studio | Linux only |
| macOS additions | Chrome, Maccy, macOS Clash Verge Rev, Claude Desktop repack, MacShot, Pulsar, Albert, Scroll Reverser, OBS repack, JetBrains Air, Ego Lite, Cida, Orca, Colima | Darwin only |
| Optional flake packages | Paperclip and Claude Desktop | Added only when the selected input exposes a compatible package |

Pi extensions are not ordinary profile packages. After `linkGeneration`, activation installs `npm:`@injaneity/pi-computer-use``, `npm:pi-agent-browser-native`, `npm:pi-a2a-adaptor`, and `npm:pi-provider-kiro` when absent, then removes the superseded `npm:pi-computer-use` and `npm:remote-pi` sources only after all desired extensions are present. This makes the computer-use package migration and Kiro provider available on fresh and existing machines without losing the old extension during a partial install.

The local package implementations and provenance are documented in [[Local Packages]]. See [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) and [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) for the package lists and overlay wiring.
