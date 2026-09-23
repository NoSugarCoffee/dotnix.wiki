The [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) directory provides packages that are absent from nixpkgs or need upstream binary adaptation.

| Package group | Packages |
|---|---|
| Agent tools | `agent-access`, `apm`, `ccstatusline`, `pi-coding-agent` |
| Local utilities | `claude-session-registry`, `translate-selection` |
| macOS repacks | `albert-darwin`, `clash-verge-rev-darwin`, `claude-desktop-darwin`, `ego-lite-darwin`, `jetbrains-air-darwin`, `obs-studio-darwin`, `ping-island-darwin`, `pi-desktop-darwin`, `pulsar-darwin` |

The binary packages use architecture-specific URLs and hashes where upstream publishes separate artifacts. npm packages use their published bundles with Nix build-time dependency repair where needed. macOS application derivations generally unpack official DMGs or archives and preserve the upstream bundle.

Ego Lite has an additional `ego-browser` wrapper. It prefers a writable Home Manager or system application bundle so the vendor updater can replace the installed app, then falls back to the immutable store copy.
