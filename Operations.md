## Normal Workflow

Use [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) from a checkout:

```sh
just switch       # build and activate the current USER/system target
just build        # build the activation package without switching
just show         # inspect flake outputs
just generations  # list Home Manager generations
just update       # update all flake inputs
just test         # run the Python activation tests
```

The target is derived from `$USER`, CPU architecture, and operating system. `scripts/local-flake.sh` supplies a temporary account-adjusted flake when needed. `just nix-proxy` configures the macOS Nix daemon to route uncached downloads through the proxy in [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix); it requires sudo.

## Configuration Boundaries

The repository manages packages, zsh, proxy/session paths, Home Manager activation, macOS launchd jobs, Nix garbage collection, Codex settings, selected Claude settings, Pi defaults, and app configuration. App modules are the unit of ownership and are imported automatically by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

Machine-local or user-writable state remains outside declarative replacement:

- Git identity and checkout-specific includes stay in `~/.gitconfig`.
- Codex and Claude files are seeded and selectively merged, so account state remains writable.
- asdf installs pinned Go, Node, Java, Maven, and Lark runtimes during best-effort activation.
- Chrome extension profiles retain their own enable/disable/remove choices.
- Linux Tailscale requires a host-managed `tailscaled`; macOS Tailscale uses its app and system extension.
- macOS app copies preserve ownership markers and local code-signing/privacy grants across rebuilds.
