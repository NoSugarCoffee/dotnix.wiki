## Managed Package Categories

[home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) declares a shared package set for command-line tools, agent tooling, runtimes, shells, editors, and utilities. Platform conditionals add operating-system-specific applications:

- Linux adds CopyQ, nixpkgs Clash Verge Rev, and OBS.
- macOS adds Chrome, the local Clash Verge Rev, Maccy, Claude Desktop, MacShot, Pulsar, Albert, Scroll Reverser, OBS, JetBrains Air, Ego Lite, Cida, Orca, and Colima.
- Apple Silicon macOS additionally receives ChatGPT desktop.
- Paperclip and Linux Claude Desktop are included only when their flake inputs expose a package for the current system.

The flake overlay supplies local packages and selected unstable packages. Codex and Claude settings are seeded or merged through activation so writable machine-owned settings can retain trust decisions and other local values.

## Local Packages

See [[Local Packages]] for every derivation under pkgs/, including source provenance, platform support, and repackaging caveats.

Source: [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
