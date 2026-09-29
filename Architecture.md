The flake builds a Home Manager configuration for each supported system. Nixpkgs supplies the base package set, overlays add local derivations and selected unstable packages, and Home Manager applies the shared module with platform-specific branches.

```mermaid
flowchart LR
  Inputs["nixpkgs and Home Manager"] --> PackageSet["System package set"]
  Unstable["nixpkgs unstable"] --> Overlay["Local overlay"]
  PackageSet --> Overlay
  Overlay --> Home["home/home.nix"]
  Pi["pi.nix overlay"] --> Home
  Home --> Target["Home Manager target"]
  Target --> Linux["x86_64-linux"]
  Target --> MacArm["aarch64-darwin"]
  Target --> MacIntel["x86_64-darwin"]
```

`flake.nix` defines the username, system list, overlay, Home Manager inputs, and target attributes. The username is exported as `.#username`, so bootstrap and CI can derive the target without duplicating it.

## Supported Systems

Linux uses the shared CLI and desktop packages plus Linux-only `copyq`, Clash Verge Rev, and OBS. macOS adds Chrome, Maccy, Claude Desktop, Pulsar, Albert, Scroll Reverser, OBS, JetBrains Air, Ego Lite, Cida, Orca, and Colima. Platform checks are made with `pkgs.stdenv.isLinux` and `pkgs.stdenv.isDarwin`.

Paperclip is included only when the `llm-agents.nix` input exposes a package for the target; x86_64-darwin therefore safely omits it. The Claude Desktop flake input is used on Linux, while the local macOS repack supplies the Darwin application.

The [Home Manager module](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) also configures Darwin launchd agents for Albert, Scroll Reverser, Colima, and Nix garbage collection. Linux receives the corresponding declarative user configuration where applicable.
