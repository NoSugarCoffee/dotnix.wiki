dotnix is a reproducible [Home Manager](https://github.com/nix-community/home-manager) configuration for Linux and macOS, pinned to nixpkgs and Home Manager 26.05. It declares packages, shell setup, application configuration, launch agents, and activation behavior in one flake.

## Capabilities

The configuration targets x86_64-linux, aarch64-darwin, and x86_64-darwin. It installs shared command-line tools and AI agents, platform-specific desktop applications, asdf-managed runtimes, Android tooling, and proxy-aware Nix behavior. macOS application bundles are copied and, where needed, placed in <code>/Applications</code> for system extensions.

See [[Getting Started]] for installation and [[Operations]] for the daily workflow.

#### Quick Reference

- First macOS setup: <code>curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash</code>
- Apply the current platform: <code>just switch</code>
- Build without activation: <code>just build</code>
- Inspect outputs: <code>just show</code>
- Run tests: <code>just test</code>
- Update inputs: <code>just update</code>

The command recipes are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile), the platform graph in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), and shared activation in [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
