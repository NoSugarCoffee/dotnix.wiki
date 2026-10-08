## Local Derivations

Local packages are exposed through the overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Darwin application derivations generally preserve upstream bundles and use architecture-specific metadata from `pin.json`; `release-pin.nix` centralizes platform selection and fetching.

| Package | Purpose and platform | Packaging notes |
|---|---|---|
| `agent-access` | Bitwarden Agent Access CLI; Linux and macOS | Uses official binaries; Linux applies `autoPatchelfHook` and OpenSSL dependencies. |
| `albert-darwin` | Albert launcher; Apple Silicon macOS | Builds the unstable Albert source with Darwin-specific Qt, bundle, wrapping, and signing fixes. |
| `cida-darwin` | Cida text translation and polishing; macOS | Copies the official notarized DMG app without patching or fixup. |
| `clash-verge-rev-darwin` | Clash Meta GUI; macOS | Repacks official per-architecture DMGs with `undmg`, without rebuilding the app. |
| `ego-lite-darwin` | Ego Lite browser and `ego-browser`; macOS | Copies the app and supplies a wrapper that prefers writable Home Manager or system bundles so EgoUpdater can update it. |
| `jetbrains-air-darwin` | JetBrains Air; macOS | Repacks the official per-architecture preview DMGs unchanged. |
| `obs-studio-darwin` | OBS Studio; macOS | Copies the official DMG app; the virtual-camera system extension cannot install from Home Manager Apps. |
| `pulsar-darwin` | Pulsar editor; Apple Silicon macOS | Repacks the release ZIP and wraps `pulsar.sh` with `PULSAR_PATH` for Home Manager’s app location. |

These packages declare binary-native provenance where they consume upstream releases. Pin updates are maintained separately in `pin.json` files by the repository’s release-pin workflow.
