## Recipes

The justfile derives USER from the environment or flake username, computes SYSTEM from the host OS and architecture, and selects the matching Home Manager configuration.

| Command | Effect |
|---|---|
| just switch | Apply the current configuration |
| just build | Build the activation package without switching |
| just generations | List Home Manager generations |
| just show | Display flake outputs |
| just update | Update flake inputs |

The direct equivalent of switch is nix run .#home-manager -- switch --flake .#USER-SYSTEM. Use nix build .#homeConfigurations.USER-SYSTEM.activationPackage when an explicit build is needed.

## Configuration Boundaries

The declarative configuration owns packages, Home Manager files, zsh, session paths, proxy variables, macOS launchd agents, Nix garbage collection, and the default Codex and managed Claude settings.

Some writable state remains machine-owned by design:

- ~/.codex/config.toml is seeded once and only its model, approval, and sandbox keys are synchronized; project trust decisions and other settings persist.
- Claude settings are merged so hooks, plugins, and other local keys survive activation.
- Git configuration and identity remain unmanaged because identities vary by checkout and use includeIf path rules.
- ~/.zshrc-local is sourced after the generated zsh configuration for private machine-specific shell settings.
- asdf installs and manages Go, Node, Java, and Maven versions; Python comes from nixpkgs.

On macOS, Colima supplies the Docker daemon in a user-space VM and a launchd agent starts it at login. Linux Docker daemon configuration is outside this Home Manager setup.

Sources: [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile), [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix), [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).
