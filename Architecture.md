dotnix builds a Home Manager configuration from a flake, selecting packages and paths from the target system.

## System Design

The flake creates one package set per supported system, applies local and Pi overlays, and passes the selected packages plus the username and home directory into [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). The Home Manager module declares packages, files, activation steps, and macOS launch agents.

The dependency and revision graph is locked in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

The main assembly path is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> PackageSet["System package set"]
  PackageSet --> Overlays["Local and Pi overlays"]
  Overlays --> Home["Home Manager module"]
  Home --> Activation["Packages files and activation"]
  Activation --> Machine["Linux or macOS home"]
```

nixpkgs supplies the stable base. nixpkgs-unstable supplies selected newer packages such as Cursor and macOS macshot; pi.nix supplies the Pi overlay; llm-agents.nix supplies prebuilt agent packages where available.

## Supported Systems

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) supports:

| System | Home target | Platform behavior |
|---|---|---|
| x86_64-linux | liangliangdai-x86_64-linux | Linux-compatible packages and the Linux Home path |
| aarch64-darwin | liangliangdai-aarch64-darwin | Apple Silicon macOS apps and launch agents |
| x86_64-darwin | liangliangdai-x86_64-darwin | Intel macOS apps where pinned |

The unqualified liangliangdai target aliases x86_64 Linux. Darwin-only packages are guarded with platform availability checks; macOS adds Chrome and Colima explicitly. The llm-agents list is filtered by both system presence and attribute availability.
