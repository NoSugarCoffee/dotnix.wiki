## Flake and Home Manager design

The flake defines one username, three supported system targets, and a Home Manager configuration for each target. Stable `nixpkgs` and Home Manager are pinned to the 26.05 release line; `nixpkgs-unstable` supplies selected newer packages through a platform-aware overlay. The `pi` input contributes its overlay, while `llm-agents` and `nur-packages` provide packages outside the stable set.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Platform-aware overlays"]
  Overlay --> Packages["Selected package set"]
  Packages --> HM["Home Manager configuration"]
  HM --> Linux["x86_64-linux"]
  HM --> ArmMac["aarch64-darwin"]
  HM --> IntelMac["x86_64-darwin"]
```

`mkPkgs` imports stable nixpkgs with `allowUnfree`, applies the extra-package and Pi overlays, and passes the result to `home-manager.lib.homeManagerConfiguration`. `home.nix` then imports every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) and supplies shared activation, shell, settings, and platform behavior.

The Intel macOS path avoids evaluating `nixpkgs-unstable`, whose current package set cannot be evaluated for that target. Intel receives stable attributes where available; packages missing there are omitted by their modules.

See [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), and [`External Package Sources`](https://github.com/NoSugarCoffee/dotnix/wiki/External-Package-Sources) for the package-source details.

## Supported Systems

| Target | Home path | Notable behavior |
| --- | --- | --- |
| `x86_64-linux` | `/home/<username>` | Uses stable nixpkgs and Linux Home Manager modules; `llm-agents` packages are available when published for the system. |
| `aarch64-darwin` | `/Users/<username>` | Uses stable nixpkgs plus the unstable overlay for selected newer packages; macOS app bundles and launchd behavior are enabled. |
| `x86_64-darwin` | `/Users/<username>` | Keeps package evaluation on stable 26.05 where unstable is unsupported; Intel-compatible external packages build locally when necessary. |

The flake exposes a generic Linux configuration plus explicitly named configurations for all three targets. The macOS bootstrap script rewrites the username only in its temporary checkout copy before selecting the matching Darwin target.

## Locked inputs

The current [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock) records these root revisions:

| Input | Revision |
| --- | --- |
| nixpkgs | `6dadaf4` |
| nixpkgs-unstable | `95b2dd0` |
| home-manager | `6eb2d33` |
| pi.nix | `fb02ea6` |
| llm-agents.nix | `5c531b6` |
| nur-packages | `8dc4ed4` |
