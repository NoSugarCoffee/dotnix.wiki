## Daily Workflow

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `USER`, host architecture, operating system, and the configuration name. The normal lifecycle is:

```sh
just build        # validate and build without activation
just switch       # activate the current configuration
just generations  # inspect Home Manager generations
just show         # inspect flake outputs
just update       # update flake.lock inputs
just test         # run the Python test suite
```

`just switch` and `just build` use [`scripts/local-flake.sh`](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/local-flake.sh), allowing a local account-injected flake when needed. On macOS, `just nix-proxy` configures the Nix daemon’s uncached downloads through the proxy in [`lib/proxy.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix) and requires `sudo`.

For CI-equivalent checks, use `nix develop -c just test`. A Linux activation package can be evaluated with the `homeConfigurations.<user>-x86_64-linux.activationPackage` output. Avoid `just switch` in a headless environment where the configured personal account or proxy is unavailable.

## Configuration Boundaries

The repository manages the reproducible baseline: package installation, zsh, application settings, launch agents, Home Manager links, platform-specific app placement, and selected agent settings. Every directory under `apps/` is imported automatically by [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

Some state intentionally remains local:

- Git identity is supplied through an untracked local include rather than the repository.
- Machine-specific shell additions belong in `~/.zshrc-local`; the managed zsh configuration owns the main file.
- Codex and Claude Code settings remain writable. Activation seeds missing files and reconciles only keys declared by the managed configuration.
- asdf manages pinned Go, Node.js, Java, and Maven versions; Python is supplied by nixpkgs.
- macOS permissions, VPN approval, Accessibility and Screen Recording grants, and Linux system services are host responsibilities.

On macOS, activation copies application bundles into the Home Manager application directory, routing system-extension bundles and explicitly listed system-folder apps to `/Applications`. Ownership is tracked with a bundle sentinel so unrelated applications are not overwritten.
