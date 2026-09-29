The [local package definitions](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) fill gaps in nixpkgs or adapt upstream applications for this configuration. Versions and hashes are pinned in each derivation; updates generally change both together.

| Derivation | Source and behavior |
| --- | --- |
| `agent-access` | Official Bitwarden binary for Linux and Darwin; Linux receives ELF patching and OpenSSL libraries. |
| `apm` | Official Microsoft tarball for Linux and Darwin; Linux receives runtime libraries and `autoPatchelfHook`. |
| `ccstatusline` | Dependency-free npm bundle wrapped with Node. |
| `claude-session-registry` | Python hook commands that record live sessions and launch `claude --resume` in zellij tabs. |
| `albert-darwin` | Builds from nixpkgs-unstable sources, removes Linux-only inputs, bundles Qt, wraps the app, and re-signs Darwin binaries. |
| `cida-darwin` | Copies the official notarized Cida 1.0.0 build 124 application from a zip. |
| `clash-verge-rev-darwin` | Copies the official 2.5.6 arm64/x64 DMG application without patching. |
| `claude-desktop-darwin` | Copies Anthropic’s universal macOS DMG; the upstream URL is unversioned and the hash pins its content. |
| `ego-lite-darwin` | Copies the official DMG and supplies an `ego-browser` wrapper that prefers writable Home Manager or system app bundles so EgoUpdater can update them. |
| `jetbrains-air-darwin` | Copies the arm64 JetBrains Air preview DMG. |
| `obs-studio-darwin` | Copies OBS 32.2.2 DMGs; the bundled virtual-camera system extension needs an app in `/Applications`. |
| `orca-darwin` | Copies Orca 1.4.216 arm64/x64 DMGs with MIT metadata and upstream release links. |
| `pulsar-darwin` | Copies the arm64 Pulsar 1.132.1 zip and sets `PULSAR_PATH` for its launcher. |

The overlay also imports selected unstable `macshot`, Cursor, Claude Code, Codex, and Albert dependencies. See [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) for the complete overlay wiring.
