## Package Categories

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is automatically imported by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Modules add packages and, where needed, settings, launch services, activation logic, or platform filters.

- Cross-platform: terminal tools (Kitty, Zellij, ripgrep), Git and hosting CLIs, Docker client, Python, Ruby, Rust, just, Android SDK command-line tools, and the common AI-agent set.
- macOS-only: GUI applications such as Chrome, Pulsar, macshot, Colima, CocoaPods, Tailscale GUI, and input methods. System-extension bundles are routed to `/Applications` during activation.
- Linux-only or Linux-specialized: CopyQ and the host-managed Tailscale daemon behavior.
- External or optional: packages are guarded by availability checks, so unsupported systems omit them instead of building a local substitute.

The managed package matrix and platform exceptions are maintained in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#managed-packages).
