The flake composes pinned Nix inputs, a local package overlay, and one Home Manager module. [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) creates package sets per supported system, then passes the selected package set and derived home arguments into [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).

The stable nixpkgs and Home Manager release are pinned to 26.05. An unstable nixpkgs input is used selectively for packages that need newer versions. Local derivations under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) are exposed through an overlay, while the Linux Claude Desktop flake retains its own compatible nixpkgs input.

The resulting Home Manager configuration manages common user packages and settings, with platform conditionals for Darwin-only applications and Linux behavior.

The main evaluation path is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> PackageSet["System package set"]
  PackageSet --> Overlay["Local package overlay"]
  Overlay --> Home["Home Manager module"]
  Home --> Activation["Platform activation package"]
```

## Supported Systems

The flake generates outputs for:

| System | Home Manager target |
| --- | --- |
| x86_64 Linux | `liangliangdai-x86_64-linux` |
| Apple Silicon macOS | `liangliangdai-aarch64-darwin` |
| Intel macOS | `liangliangdai-x86_64-darwin` |

The unqualified username target aliases the x86_64 Linux configuration. The exported `username` value is also consumed by CI and the bootstrap script.
