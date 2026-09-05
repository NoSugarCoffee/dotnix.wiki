The flake pins stable nixpkgs and Home Manager to the 26.05 release, imports nixpkgs-unstable selectively for packages that need newer versions, and exposes Home Manager configurations, apps, a development shell, and the configured username.

A single local overlay calls packages under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs), adds selected unstable packages, and patches platform-specific behavior such as Scroll Reverser's macOS bundle. Each Home Manager target imports [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) with the selected package set and derived username/home directory.

The configuration flow is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Local package overlay"]
  Overlay --> Packages["Platform package set"]
  Packages --> Home["Home Manager module"]
  Home --> Targets["Linux and macOS targets"]
  Targets --> Activation["Home Manager activation"]
```

## Supported Systems

The exported systems are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The Home Manager module also recognizes aarch64 Linux when calculating platform behavior.

Linux receives nixpkgs packages such as CopyQ, Clash Verge Rev, and OBS Studio, plus the Linux Claude Desktop flake package when available. macOS receives official-app repacks and macOS-specific packages including Chrome, Maccy, Claude Desktop, Ping Island, OBS Studio, JetBrains Air, and Scroll Reverser.

The platform matrix and conditional package lists are in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
