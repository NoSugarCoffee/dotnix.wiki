## Package Categories

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is imported automatically by `home.nix`. Modules add packages and may also provide configuration, activation scripts, launchd agents, or systemd user services.

- **Cross-platform tools:** Git, GitHub and GitLab CLIs, Docker client, just, pnpm, Python, Ruby, Rust, Nix completions, terminal tools, AI agents, Pi extensions, and network utilities.
- **macOS applications:** Chrome, Cursor, JetBrains Air, Pulsar, Colima, CocoaPods, Tailscale, OBS, MacShot, 1Password, Albert, Maccy, Scroll Reverser, Cida, DigUp, and other Darwin-filtered bundles.
- **Linux-specific applications:** CopyQ and Linux variants of services and command-line tools.
- **Runtime tooling:** asdf activation installs pinned Go, Node, Java, Maven, and Lark CLI versions; Android SDK activation exports `ANDROID_HOME` and `ANDROID_SDK_ROOT`.

Platform filters use `lib.optional`, `lib.optionals`, or `lib.meta.availableOn`, so unsupported packages are omitted rather than forcing a build. App bundles are copied and managed by the shared activation in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

The [External Package Sources](https://github.com/NoSugarCoffee/dotnix/wiki/External-Package-Sources) page describes packages supplied outside stable nixpkgs.
