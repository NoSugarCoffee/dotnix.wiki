The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current account and system from <code>$USER</code>, architecture, and operating system. Its normal recipes are:

| Command | Purpose |
|---|---|
| <code>just switch</code> | Build and activate the current platform configuration |
| <code>just build</code> | Build the activation package without switching |
| <code>just generations</code> | List Home Manager generations |
| <code>just show</code> | Show flake outputs |
| <code>just update</code> | Update all flake inputs |
| <code>just test</code> | Run the Python test suite with CI-compatible tools |
| <code>just nix-proxy</code> | Configure the macOS Nix daemon proxy; requires sudo |

For a local checkout, <code>just switch</code> uses [scripts/local-flake.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/local-flake.sh) so the account and local source are resolved for the current user. Inspect or build before switching when reviewing changes. Use [scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) only for initial macOS setup or its documented repair paths.

#### Configuration Boundaries

Home Manager owns the zsh configuration, packages, launch agents, application files, and declared tool settings. It imports every directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), so adding an app module adds it to the configuration.

Some state intentionally remains machine-local:

- Git identity and checkout-specific includes stay in <code>~/.gitconfig</code>.
- Local shell overrides belong in untracked <code>~/.zshrc-local</code>.
- Codex and Claude Code settings are seeded and selectively merged; unmanaged keys remain writable.
- asdf installs pinned Go, Node, Java, Maven, and Lark versions during best-effort activation.
- macOS app copies, code-signing identity, privacy grants, keychain state, and system extensions depend on the host.

On macOS, uncached Nix downloads use the daemon proxy configured by [lib/proxy.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix). Use <code>DOTNIX_DIRECT=1</code> when direct downloads are required.
