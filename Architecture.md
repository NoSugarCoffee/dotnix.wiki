The flake separates platform selection, package construction, and Home Manager activation. A single username value drives configuration names and home paths; each supported system receives a matching Home Manager configuration.

```mermaid
flowchart LR
  Inputs["nixpkgs and Home Manager"] --> Flake["flake.nix outputs"]
  Agents["llm-agents input"] --> Flake
  NUR["nur-packages input"] --> Overlay["Package overlay"]
  Unstable["nixpkgs unstable"] --> Overlay
  Overlay --> Flake
  Flake --> Home["home.nix and apps modules"]
  Home --> Activation["Home Manager generation"]
```

The [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) inputs stable nixpkgs 26.05, an unstable nixpkgs overlay for selected tools, Home Manager, pi.nix, <code>llm-agents</code>, and <code>nur-packages</code>. <code>extraPackagesOverlay</code> exposes <code>pkgs.nosugarcoffee</code> and selected unstable packages. AI package names are filtered against the selected system, so unavailable builds are skipped rather than rebuilt locally.

[home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports every directory under <code>apps/</code>. Each app module can contribute packages, configuration, activation, and launch agents. On macOS, activation copies application bundles, routes bundles with system extensions to <code>/Applications</code>, and preserves privacy grants by re-signing eligible copies with a local identity.

#### Supported Systems

- <code>x86_64-linux</code>: Linux Home Manager configuration, including Linux-supported AI agents and CLI tools.
- <code>aarch64-darwin</code>: Apple Silicon macOS configuration with macOS applications and external repacks.
- <code>x86_64-darwin</code>: Intel macOS configuration; packages absent from external caches can build through the overlay against nixpkgs 26.05.

System-specific package availability is selected in the flake and individual [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) modules.
