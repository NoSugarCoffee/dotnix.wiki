## Flake design

The flake pins stable nixpkgs and Home Manager to 26.05, imports nixpkgs-unstable for selected packages, and exposes Home Manager apps, configurations, a development shell, and the `username` output. `flake-utils` supplies the per-system structure. The Linux Claude Desktop input keeps its own older nixpkgs because its build still references the removed `nodePackages.asar` attribute.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Pkgs["mkPkgs per system"]
  Overlay["Local package overlay"] --> Pkgs
  Pkgs --> Home["Home Manager module"]
  User["username output"] --> Targets["Platform targets"]
  Targets --> Home
  Home --> Switch["Activation package"]
```

## Platform targets

The supported systems are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The default Linux configuration is `liangliangdai`; explicit attributes append the system, such as `liangliangdai-aarch64-darwin`. Darwin home directories use `/Users/<username>` and Linux uses `/home/<username>`.

`home/home.nix` selects packages using `pkgs.stdenv.isLinux` and `pkgs.stdenv.isDarwin`. Linux uses nixpkgs packages for CopyQ, Clash Verge Rev, and OBS; macOS uses local repacks and native tools such as Colima, Maccy, and Google Chrome. Claude Desktop is supplied by the flake input on Linux and by a local DMG repack on macOS.

## Supported Systems

All three targets use the same Home Manager module and common CLI package set. Platform-specific branches add GUI applications and launchd agents only on macOS. The overlay exposes local packages for every system, while package metadata restricts Darwin-only derivations to `aarch64-darwin` and `x86_64-darwin` where appropriate.

Source: [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
