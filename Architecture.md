The flake is the composition root: it pins stable nixpkgs and Home Manager, imports unstable selectively, registers local derivations in an overlay, and exposes Home Manager configurations for each supported target.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Pkgs["Platform package set"]
  Local["pkgs local derivations"] --> Overlay["Local overlay"]
  Pkgs --> Overlay
  Overlay --> Home["home/home.nix"]
  Home --> Config["Home Manager configuration"]
  Config --> Linux["x86_64-linux"]
  Config --> Intel["x86_64-darwin"]
  Config --> Arm["aarch64-darwin"]
```

`mkPkgs` enables unfree packages and applies the local overlay. `mkHomeConfiguration` derives the home directory and platform flags, then passes the selected packages and the username into [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). The same username drives the flake output names and bootstrap target.

The flake also exports a Home Manager app, a `devShell` containing `just`, the username, and an overlay suitable for the local package set. The separate `claude-desktop` input retains its own older nixpkgs because its build still depends on `nodePackages.asar`.

## Platform behavior

Linux uses the `x86_64-linux` configuration. macOS has separate Intel and Apple Silicon outputs. Platform conditionals in Home Manager select Linux packages such as CopyQ and the nixpkgs OBS build, or macOS bundles such as Chrome, Colima, Ego Lite, PI-Desktop, and the repacked desktop applications.

The local overlay also imports `albert-darwin`, `macshot`, and `code-cursor` from nixpkgs-unstable where the stable branch is too old or does not provide the needed package. See [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) for the complete input and output definitions.
