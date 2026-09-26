The flake constructs Home Manager configurations from a shared module and a platform-aware package set. Stable nixpkgs supplies the base package universe; a separate unstable import supplies selected newer packages. Local derivations are added through an overlay, so `home/home.nix` can consume them like any other package.

The flow from inputs to an activated environment is:

```mermaid
flowchart LR
  I["Flake inputs"] --> P["Platform package set"]
  P --> O["Local package overlay"]
  O --> H["Home Manager module"]
  H --> A["Activation package"]
```

The username is defined once in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). The same value determines Home Manager attribute names, the home directory, bootstrap target, and CI-facing flake output.

## Supported Systems

The flake exposes `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. It also provides the default Home Manager app and a `just`-only development shell for each system.

Linux uses the native nixpkgs versions of packages such as Clash Verge Rev, OBS Studio, and CopyQ, and can use the Linux Claude Desktop flake package. macOS selects local DMG repacks for applications unavailable or unsuitable in nixpkgs, including Clash Verge Rev, Claude Desktop, Pulsar, OBS Studio, JetBrains Air, Ego Lite, PI-Desktop, CIDA, and Orca. macOS also enables Colima through a launchd agent for the Docker client.

Platform selection and package branching are implemented in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
