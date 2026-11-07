## Package Selection and Caching

The package overlays are defined in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). `nur-packages` is imported under the `nosugarcoffee` namespace. On systems with published packages, the flake uses `nur-packages.packages.${system}`; otherwise it filters the overlay for packages available on the host platform. This is why modules can use expressions such as `lib.optional (pkgs.nosugarcoffee ? heyclicky)` without creating platform failures.

The AI package list is kept in `llmAgentsPackages` and filtered against the selected system. It includes `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip`. The input follows its own nixpkgs-unstable pin so its binary cache can match its builds.

`flake.lock` pins all input revisions. Run `just update` to refresh those pins; CI builds the resulting configurations before an automated update can merge.

On macOS, bootstrap adds cache.nixos.org mirrors and the NoSugarCoffee Cachix cache to the system daemon configuration. The normal user configuration also manages cache ordering. The README documents the proxy path for uncached release assets and unfree packages.
