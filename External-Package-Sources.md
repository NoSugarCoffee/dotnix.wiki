## Package Selection

The flake imports three main nixpkgs variants: stable `nixos-26.05` for Linux, `nixpkgs-26.05-darwin` for macOS, and `nixpkgs-unstable` for selected packages that are newer or absent from the stable pin. An overlay adds the external package namespaces and platform-specific fallbacks.

`llmAgentsPackages` is built from the names declared in `flake.nix`: `antigravity-cli`, `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `cursor-agent`, `grok-bot`, and `orca`. The list is filtered against the package attributes available for each system. Pi is handled separately with `piPackage` because its platform coverage differs.

`nur-packages` is exposed as `pkgs.nosugarcoffee`. On systems with published packages, the flake uses that package set directly; on Intel macOS, where the upstream unstable evaluation has no package set, the overlay is filtered and evaluated against the project’s 26.05 package set.

## Binary Caches

Home Manager writes substituters for the TUNA and USTC mirrors, Pi, nix-community, Numtide, NoSugarCoffee, and the NixOS cache. The macOS bootstrap adds the required system-level mirrors and trusted user before the first switch, because the daemon does not use user-level substituters until the user is trusted.

The [Nix module](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) keeps the cache keys and weekly garbage-collection settings. The [flake](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) keeps package selection and input relationships.
