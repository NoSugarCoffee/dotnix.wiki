## Routine Commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives the current architecture and builds the configuration name from `$USER` and the detected platform.

| Command | Effect |
|---|---|
| `just switch` | Apply the configuration using a local temporary flake when account injection is needed. |
| `just build` | Build the activation package without applying it. |
| `just generations` | Show Home Manager generations. |
| `just show` | Display flake outputs. |
| `just update` | Update all flake inputs. |
| `just test` | Run Python tests with CI-compatible Bash, rsync, and GNU coreutils. |
| `just nix-proxy` | Configure the Nix daemon proxy on macOS; requires administrator access. |

Use `nix flake check` for flake checks and the platform-specific activation build when validating package evaluation.

## Configuration Boundaries

[home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports every `apps/*` module, installs packages, links configuration, and performs platform activation. The following boundaries remain intentional:

- zsh is declarative; machine-local shell additions belong in an untracked `~/.zshrc-local`.
- Git identity stays in a hand-written `~/.gitconfig` with local include rules.
- Codex and Claude Code settings remain writable; activation seeds missing files and resets only declared managed keys.
- asdf manages pinned Go, Node, Java, and Maven versions; Python comes from nixpkgs.
- macOS app copies are placed in the Home Manager applications directory, while bundles containing system extensions go to `/Applications`.
- macOS proxy routing is configured for the Nix daemon separately from shell proxy variables.

See [[Getting Started#Bootstrap-Notes|bootstrap notes]] before the first macOS switch and [[Packages]] for package-source behavior.
