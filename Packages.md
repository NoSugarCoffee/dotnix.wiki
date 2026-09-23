The package set is declared in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). Most CLI tools are shared; conditional lists add platform-native applications.

Common packages cover coding agents and supporting tools, terminals and shells, Git hosting CLIs, Docker client tooling, runtimes, browsers, editors, and translation utilities. Python comes from nixpkgs with pip and IPython; Go, Node, Java, and Maven are handled by activation-time asdf setup.

Linux adds CopyQ, Clash Verge, and OBS from nixpkgs, plus Linux Claude Desktop when available. macOS adds Chrome, Maccy, Darwin application repacks, MacShot, Pulsar, Albert, Scroll Reverser, Ping Island, Ego Lite, PI-Desktop, and Colima.

The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes local packages and selected unstable packages. See [[Local Packages]] for the complete local derivation inventory.
