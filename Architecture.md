## Design

The flake defines shared inputs, a single username, supported systems, a local package overlay, and Home Manager outputs. Each system imports stable nixpkgs with the overlay; selected packages come from nixpkgs-unstable when the stable branch is unsuitable.

~~~mermaid
flowchart LR
  I["Flake inputs"] --> O["Local package overlay"]
  O --> P["System package set"]
  P --> H["Home Manager configuration"]
  H --> U["User environment"]
~~~

`nixpkgs` and Home Manager track the 26.05 release lines. `nixpkgs-unstable` supplies selected packages such as `albert-darwin`, `macshot`, `code-cursor`, `claude-code`, and `codex`. The Claude Desktop Linux input keeps its own older nixpkgs because its build still requires the removed `nodePackages.asar`.

The `username` value is the single source for configuration attribute names, home directories, bootstrap evaluation, and CI-facing configuration selection. The overlay calls local derivations from `pkgs/`, then adds platform-specific overrides and packages imported from unstable.

## Supported Systems

The flake exposes `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Home Manager creates matching configurations for Linux and both Intel and Apple Silicon macOS. Linux receives the Linux-only desktop applications available in nixpkgs; macOS receives the Darwin repacks and launchd agents defined by `home/home.nix`.

The default Home Manager configuration targets `x86_64-linux`; platform-specific attributes should be selected explicitly for macOS.
