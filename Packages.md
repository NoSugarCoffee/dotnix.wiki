The `apps/` directory is the package and configuration inventory. `home.nix` imports every app directory automatically, while each module decides which packages and settings apply to the current platform.

## Package categories

- Cross-platform tools include Git, GitHub and GitLab CLIs, terminal tools, language tooling, Nix utilities, AI agents, and shared configuration for shells and editors.
- macOS-only modules provide desktop applications such as Chrome, Pulsar, Colima, CocoaPods, Vicinae, Scroll Reverser, and macOS-specific app placement.
- Linux-only modules include desktop utilities such as CopyQ and platform-specific service behavior.
- Some packages are conditional within a category: Discord is omitted on ARM Linux, and several agent or app packages are omitted on Intel macOS when upstream does not ship them.

The managed set includes Obsidian, OBS Studio, Kitty, Zellij, asdf, Rust, Python, Ruby, Android SDK tools, Tailscale, Clash Verge Rev, and the agent tools listed in the [README package table](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).

The [Obsidian module](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/obsidian/default.nix) contributes `pkgs.obsidian` directly. The Antigravity CLI binary comes from the agent overlay, while its writable settings are reconciled during activation from [managed.json](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/antigravity-cli/managed.json).

## External Package Sources

See [[External Package Sources]] for the cache and overlay rules used when a package is not provided by the selected nixpkgs revision.
