## Daily Workflow

Use the [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) recipes from the repository root:

| Command | Effect |
| --- | --- |
| `just switch` | Build and activate the current account and platform configuration |
| `just build` | Build the Home Manager activation package without switching |
| `just generations` | List Home Manager generations |
| `just show` | Display flake outputs |
| `just update` | Update all flake inputs |
| `just test` | Run the Python tests with CI-compatible Bash, rsync, and coreutils |
| `just nix-proxy` | Configure the macOS Nix daemon to use the proxy; requires `sudo` |

The target is derived from `$USER` (or the flake username), machine architecture, and operating system. `scripts/local-flake.sh` supplies a temporary account-adjusted source when needed.

## Configuration Boundaries

Home Manager owns declared packages, application settings shipped with those packages, shell setup, launch agents, Nix garbage collection, and macOS app placement. `home.nix` imports every application module and performs shared activation.

Some state remains intentionally writable or machine-local:

- Git identity and checkout-specific includes stay in a hand-written `~/.gitconfig`.
- Codex and Claude Code settings are seeded and selectively merged; unmanaged keys remain writable.
- asdf installs pinned Go, Node, Java, Maven, and Lark versions during activation; Python comes from nixpkgs.
- macOS app copies are placed in `~/Applications/Home Manager Apps`, except bundles with system extensions, which require `/Applications`.
- Tailscale's Linux daemon is host-managed. Colima is the macOS Docker runtime.

For uncached macOS downloads, the daemon uses the proxy from [lib/proxy.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix). Use `DOTNIX_DIRECT=1` with bootstrap or proxy setup when direct access is intended.
