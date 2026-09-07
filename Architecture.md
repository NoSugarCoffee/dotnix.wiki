The flake combines pinned nixpkgs and Home Manager inputs with a local overlay. The overlay exposes packages from `pkgs/`, imports selected unstable packages, and applies platform-specific fixes before the Home Manager module consumes the resulting package set.

The configuration flow is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Local package overlay"]
  Overlay --> Pkgs["Platform package set"]
  Pkgs --> Module["home/home.nix"]
  Module --> Targets["Home Manager targets"]
  Targets --> Switch["Activation package"]
```

## Supported Systems

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) generates outputs for x86_64-linux, aarch64-darwin, and x86_64-darwin. The Home Manager helper also recognizes aarch64-linux when deciding Linux behavior. Darwin uses a macOS home directory and adds GUI applications; Linux uses a Linux home directory and adds Linux-native packages.

Home Manager receives the selected package set plus `username`, `homeDirectory`, and the optional Linux Claude Desktop package. The module then selects common and platform-specific packages with `lib.optionals` and defines activation steps and launch agents.

## Inputs and Overlay

nixpkgs is pinned to the 26.05 release and Home Manager follows it. An unstable nixpkgs input supplies packages that have not landed in stable. The overlay also repacks upstream macOS artifacts and provides local tools such as [pi-coding-agent](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs/pi-coding-agent), claude-session-registry, translate-selection, apm, agent-access, and ccstatusline.
