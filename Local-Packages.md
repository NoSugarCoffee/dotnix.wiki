The [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) tree contains packages absent from, too old in, or unsuitable for the pinned nixpkgs release. Release URLs and hashes are kept in per-package `pin.json` files and interpreted by the shared [release-pin.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/pkgs/release-pin.nix) helper.

| Package | Platform | Purpose and implementation notes |
|---|---|---|
| `agent-access` | Linux and Darwin | Official Bitwarden Agent Access binary; Linux uses `autoPatchelfHook` and OpenSSL, while Darwin uses the prebuilt binary directly. |
| `albert-darwin` | Apple Silicon Darwin | Builds Albert from unstable nixpkgs sources, adapts Qt/CMake for macOS, wraps the main executable, and re-signs bundle components. |
| `cida-darwin` | Apple Silicon Darwin | Copies the official notarized Cida DMG app unchanged; Apache-2.0 binary-native source. |
| `clash-verge-rev-darwin` | Darwin | Repacks the official architecture-specific DMG without patching or fixup. |
| `ego-lite-darwin` | Darwin | Repacks the official app and exposes its embedded `ego-browser`; the wrapper prefers writable Home Manager or system bundles so EgoUpdater can update the app. |
| `jetbrains-air-darwin` | Darwin | Repacks the official per-architecture preview DMG without patching or fixup. |
| `obs-studio-darwin` | Darwin | Copies the official notarized OBS app. The virtual camera cannot install from a Home Manager app link, but recording, capture, streaming, and websocket features remain available. |
| `pulsar-darwin` | Apple Silicon Darwin | Repacks the official release ZIP and wraps `pulsar.sh` with `PULSAR_PATH` so the app can locate its bundle from Home Manager’s link directory. |

Most Darwin application packages are binary-native repacks: they preserve upstream bundles and intentionally skip build/fixup phases. The overlay selects them through `callPackage`; host metadata prevents incompatible derivations from being evaluated into other systems.
