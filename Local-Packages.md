The local derivations are wired into the overlay in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and use [`lib/release-pin.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/release-pin.nix) where release metadata is stored in a per-app `pin.json`.

## Derivations

| Package | Platforms | Source and implementation |
|---|---|---|
| `agent-access` | Linux, Intel and Apple Silicon macOS | Bitwarden’s prebuilt `aac` release; Linux binaries use `autoPatchelfHook`. |
| `albert-darwin` | Apple Silicon macOS | Unstable Albert source adapted for Darwin, Qt6, and a bundled `Albert.app`. |
| `cida-darwin` | Apple Silicon macOS | Official Cida DMG mounted with `hdiutil` and copied as an app bundle. |
| `clash-verge-rev-darwin` | Intel and Apple Silicon macOS | Official release DMG unpacked with `undmg`. |
| `ego-lite-darwin` | Intel and Apple Silicon macOS | Official DMG copied verbatim; `ego-browser` selects the writable installed bundle at runtime. |
| `jetbrains-air-darwin` | Apple Silicon macOS | JetBrains Air DMG extracted with 7-Zip because its GPT layout is not handled by `undmg`. |
| `obs-studio-darwin` | Intel and Apple Silicon macOS | Official OBS DMG copied verbatim; its virtual-camera system extension requires `/Applications`. |
| `pulsar-darwin` | Apple Silicon macOS | Official release ZIP unpacked and wrapped with `PULSAR_PATH` pointing at the bundle. |
| `scroll-reverser` | Platform support follows nixpkgs | nixpkgs derivation extended to delete AppleDouble `._*` files that invalidate the app seal. |

Each binary release is pinned by version and hash. The release pin helper selects the architecture-specific URL and hash, so a missing platform entry prevents accidental evaluation on unsupported systems. The DMG/ZIP packages are repacks rather than source builds and retain their upstream licenses and provenance metadata.

## Maintenance notes

`release_pins.py` updates the version/hash data for packages whose upstream release metadata is supported. The `apps/*/package.nix` files contain the important runtime caveats: writable app copies for Ego Lite, app placement for OBS, and wrapper/path handling for Pulsar and Albert.

Source: the [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) package files and [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).
