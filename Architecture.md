## System Design

The [flake](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) pins stable nixpkgs and Home Manager, imports unstable selectively, and exposes Home Manager configurations, apps, and a development shell. `home/home.nix` is the shared module: it receives the selected package set, username, home directory, and the optional Linux Claude Desktop package.

A local overlay turns derivations under [`pkgs/`](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) into packages available to the module. The module selects common packages and platform-specific applications using `stdenv.isLinux` and `stdenv.isDarwin`.

```mermaid
flowchart LR
  F[flake.nix] --> P[Package sets and overlay]
  P --> H[home/home.nix]
  H --> C[Home Manager configuration]
  C --> A[Activation and user environment]
```

## Supported Systems

| System | Target |
| --- | --- |
| x86_64 Linux | `liangliangdai-x86_64-linux` and shorthand `liangliangdai` |
| Apple Silicon macOS | `liangliangdai-aarch64-darwin` |
| Intel macOS | `liangliangdai-x86_64-darwin` |

Linux receives CopyQ, Clash Verge Rev, and OBS from nixpkgs. macOS receives native GUI applications and local repackages.
