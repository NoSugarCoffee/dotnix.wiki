The configuration is assembled by [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). It imports pinned nixpkgs and Home Manager, overlays local packages from `pkgs/`, and constructs one Home Manager configuration per supported system. [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) contains the user environment and receives the username, home directory, and platform package context as arguments.

The package overlay combines local derivations with selected unstable packages. Home Manager then installs the resulting package set, writes portable configuration files, and runs activation steps for settings that must remain writable.

The main data flow is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Package overlay"]
  Overlay --> Config["Home Manager configuration"]
  Config --> Activation["Activation package"]
  Activation --> Environment["User environment"]
```

## Supported Systems

The flake exposes `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The Linux Home Manager target is `liangliangdai-x86_64-linux` (with the shorter username target also available). macOS targets are `liangliangdai-aarch64-darwin` and `liangliangdai-x86_64-darwin`.

Platform conditionals in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) add Linux or macOS applications as appropriate. The Claude Desktop flake package is selected only where that input exposes a matching Linux package; macOS uses the local repackaged derivation.
