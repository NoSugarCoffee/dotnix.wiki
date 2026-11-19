The flake composes pinned package sources with Home Manager configurations for three targets. `flake.nix` selects the platform package set, overlays external packages, and passes the selected packages and account paths into `home.nix`, which imports every directory under `apps/`.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["Platform package set"]
  Packages --> Overlay["External overlays"]
  Overlay --> Home["Home Manager configuration"]
  Home --> Apps["apps modules"]
  Apps --> Activation["User environment and activation"]
```

The main inputs are [nixpkgs](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), the Darwin-specific nixpkgs branch, nixpkgs-unstable for selected newer tools, [home-manager](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), `pi.nix`, `llm-agents.nix`, and the repository’s `nur-packages` collection. `home-manager` follows the main nixpkgs input; the two external package collections keep their own pins so their binary caches match.

`mkPkgs` uses `nixpkgs-darwin` on Darwin and `nixpkgs` on Linux, enables unfree packages, and applies the local overlay plus the `pi.nix` overlay. The overlay exposes `nosugarcoffee` and selected unstable tools. Intel macOS keeps compatible 26.05 attributes where nixpkgs-unstable no longer evaluates.

[home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) discovers app modules automatically, sets the platform home directory, and defines shared macOS app-copy activation. The resulting configurations expose Linux, Apple Silicon macOS, and Intel macOS targets, plus a development shell containing `just`.

## Supported Systems

| Target | Home directory | Package behavior |
| --- | --- | --- |
| `x86_64-linux` | `/home/<username>` | Uses nixpkgs 26.05 with overlays and Linux-compatible app modules. |
| `aarch64-darwin` | `/Users/<username>` | Uses the Darwin package branch and macOS activation behavior. |
| `x86_64-darwin` | `/Users/<username>` | Uses Darwin packages; selected tools fall back to stable attributes because unstable no longer evaluates this target. |

The `llm-agents` package list is filtered by system availability, so unsupported agents are omitted rather than built locally. macOS applications containing system extensions are copied to `/Applications`; other bundles go to the Home Manager applications directory.
