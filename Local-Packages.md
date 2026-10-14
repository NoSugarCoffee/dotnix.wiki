The repository has nine local derivations, used where nixpkgs lacks a package or where the upstream bundle needs a platform-specific adaptation. Release-pinned downloads use adjacent `pin.json` files and the shared [release-pin.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/release-pin.nix) helper.

## Package Implementations

| Package | Platforms | Source and notable behavior |
|---|---|---|
| [agent-access](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/agent-access/package.nix) | Linux, Darwin | Official prebuilt Bitwarden Agent Access archive; Linux receives `autoPatchelfHook` and runtime libraries. |
| [albert](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/albert/package.nix) | Apple Silicon Darwin | Builds the unstable nixpkgs source with Darwin Qt/CMake adjustments and places `Albert.app` in Applications. |
| [cida](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/cida/package.nix) | Apple Silicon Darwin | Copies the official notarized DMG app without patching or fixup. |
| [clash-verge-rev](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/clash-verge-rev/package.nix) | Intel and Apple Silicon Darwin | Repackages official release DMGs with `undmg`; architecture hashes are pinned. |
| [ego-lite](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/ego-lite/package.nix) | Intel and Apple Silicon Darwin | Repackages the official DMG and wraps the bundled `ego-browser`; runtime selection prefers a writable installed bundle for updater compatibility. |
| [jetbrains-air](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/jetbrains-air/package.nix) | Apple Silicon Darwin | Extracts the official preview DMG with 7-Zip because its GPT layout is not handled by `undmg`. |
| [obs-studio](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/obs-studio/package.nix) | Intel and Apple Silicon Darwin | Copies the notarized official DMG app verbatim. The macOS virtual-camera extension cannot install from a Home Manager app link. |
| [pulsar](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/pulsar/package.nix) | Apple Silicon Darwin | Extracts the release ZIP and sets `PULSAR_PATH` so the app finds its bundle under Home Manager’s app directory. |
| [scroll-reverser](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/scroll-reverser/package.nix) | Darwin | Extends the nixpkgs package by deleting AppleDouble `._*` sidecars that invalidate the app seal. |

Most Darwin repacks preserve upstream app bundles and rely on [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) to copy and, when possible, re-sign ad-hoc applications in `~/Applications/Home Manager Apps`. The overlay wiring for these packages is in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).
