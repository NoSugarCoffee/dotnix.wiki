## Managed package categories

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The README table groups the resulting environment into AI agents, terminal tools, editors, development tools, browsers, screen capture, networking, and utilities.

Most CLI tools are cross-platform. macOS-only examples include Chrome, Colima, CocoaPods, JetBrains Air, Pulsar, Tailscale's app, and `macshot`; Linux-only examples include CopyQ. Tailscale uses the standalone app and bundle CLI on macOS, while Linux receives the `tailscale` package and expects a host-managed `tailscaled` service.

macOS app bundles are copied by the activation in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Bundles with system extensions go to `/Applications`; ordinary bundles go to `~/Applications/Home Manager Apps`. Ownership is tracked with a sentinel so unrelated applications are left alone.

The `macshot` module handles Intel macOS explicitly: it uses `pkgs.macshot` only when the attribute exists and is available for the host platform, so the missing Intel package does not break evaluation.
