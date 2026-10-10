The [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) directory contains local derivations for packages absent from, or unsuitable in, the selected nixpkgs revision. Release metadata is generally kept in a neighboring pin.json and interpreted by pkgs/release-pin.nix.

## Package Inventory

| Package | Platform | Purpose and build approach |
|---|---|---|
| agent-access | Linux and macOS | Official Bitwarden prebuilt CLI; Linux uses autoPatchelf and runtime libraries. |
| albert-darwin | Apple Silicon macOS | Builds Albert from unstable nixpkgs sources with Darwin/Qt fixes and bundle signing. |
| cida-darwin | Apple Silicon macOS | Copies the official notarized Cida DMG app unchanged. |
| clash-verge-rev-darwin | Intel and Apple Silicon macOS | Repackages official architecture-specific DMGs with undmg. |
| ego-lite-darwin | Intel and Apple Silicon macOS | Repackages the official DMG and exposes its ego-browser helper through a writable-app-aware wrapper. |
| jetbrains-air-darwin | Apple Silicon macOS | Extracts the official Air DMG with 7-Zip because its GPT layout is not handled by undmg. |
| obs-studio-darwin | Intel and Apple Silicon macOS | Copies the official notarized OBS app; the virtual-camera system extension cannot install from Home Manager's app-link location. |
| pulsar-darwin | Apple Silicon macOS | Repackages the official release ZIP and sets PULSAR_PATH for the wrapped launcher. |

Most Darwin app derivations disable patch, configure, build, and fixup phases to preserve upstream bundles and signatures. The architecture-specific hashes and versions in pin.json are part of the reproducible input.

The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes these packages to Home Manager. Some tools instead come from unstable nixpkgs or llm-agents.nix; they are not duplicated under pkgs/.
