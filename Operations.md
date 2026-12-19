## Routine workflow

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the target from `USER`, CPU architecture, and operating system. Run commands from the flake root:

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current target. |
| `just build` | Build its Home Manager activation package without switching. |
| `just generations` | List Home Manager generations. |
| `just show` | Inspect flake outputs. |
| `just update` | Update all flake inputs. |
| `just test` | Run the Python test suite with CI-compatible shell tools. |

For a Linux closure, CI builds `homeConfigurations.<username>-x86_64-linux.activationPackage`. `nix flake check` alone does not instantiate all `home.packages`; package evaluation is covered separately by CI.

## Configuration Boundaries

Declarative configuration covers packages, shell setup, proxy variables, app bundles, launch agents, Nix garbage collection, and selected Codex, Claude Code, and Pi settings. `home.nix` imports app modules automatically and coordinates activation ordering.

Machine-local state remains writable: Git identity is supplied through an optional local include, agent settings merge only managed keys, and asdf installs pinned Go, Node, Java, Maven, and Lark runtimes during activation. Docker uses Colima on macOS while the Linux daemon remains host-managed; Tailscale likewise uses the macOS app or a Linux host service.

The Nix module keeps the newest two generations per writable profile during its weekly GC job and configures caches for Pi, community builds, Numtide, NoSugarCoffee, and nixpkgs. User-level substituter ordering requires the account to be trusted by the Nix daemon.
