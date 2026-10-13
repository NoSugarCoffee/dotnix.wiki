## Local derivations

These packages are defined under `apps/*/package.nix` and exposed through the overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Release assets and hashes are kept in adjacent `pin.json` files.

| Package | Platform | Source and caveat |
|---|---|---|
| agent-access 0.11.0 | Linux and Darwin | Official Bitwarden prebuilt archive; architecture-specific binaries. |
| albert | aarch64-darwin | Built from unstable nixpkgs source with Darwin Qt/CMake adjustments; the overlay avoids the older stable source layout. |
| cida 1.5.1 | aarch64-darwin | Official notarized DMG copied into Applications; binary-native Apache-2.0 software. |
| clash-verge-rev 2.5.8 | aarch64- and x86_64-darwin | Official architecture-specific DMGs repacked with `undmg`; no patching or fixup. |
| ego-lite 0.5.1.13 | aarch64- and x86_64-darwin | Official DMG with a wrapper for `ego-browser`; writable installed bundles are preferred so EgoUpdater can update them. |
| jetbrains-air 262.1037.6 | aarch64-darwin | Official JetBrains DMG extracted with 7-Zip because the current GPT image is not compatible with `undmg`. |
| obs-studio 32.2.2 | aarch64- and x86_64-darwin | Official DMG copied verbatim. The macOS virtual-camera system extension cannot install from Home Manager’s app-link directory. |
| pulsar 1.132.1 | aarch64-darwin | Official GitHub release ZIP; wrapper sets `PULSAR_PATH` so the app works from the Home Manager app directory. |
| scroll-reverser | nixpkgs-supported platforms | Overrides the nixpkgs derivation to remove AppleDouble `._*` files that would invalidate the app seal. |

Most Darwin repacks preserve upstream binary provenance and do not compile source. `lib/release-pin.nix` centralizes pin parsing and architecture selection. See [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) for implementation details.
