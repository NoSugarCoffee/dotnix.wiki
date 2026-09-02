Routine operations are exposed by the [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile):

| Command | Effect |
| --- | --- |
| `just switch` | Apply the Home Manager configuration for the current user and platform |
| `just build` | Build the activation package without switching |
| `just generations` | Show existing Home Manager generations |
| `just update` | Update all flake inputs |
| `just show` | Display available flake outputs |

The underlying commands use `nix run .#home-manager` and the platform-derived `homeConfigurations` target.

## Configuration Boundaries

[zsh](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) is managed so the generated shell receives the configured session path, including `~/.asdf/shims`. A pre-existing `~/.zshrc` must be moved aside before the first switch; machine-specific additions belong in the untracked `~/.zshrc-local`.

Git is installed but its configuration is deliberately unmanaged. Identity varies by checkout and is maintained through local `includeIf` files rather than a generated store symlink.

asdf manages Go, Node, Java, and Maven and attempts to track current versions on each switch; project-specific versions remain in `.tool-versions`. Python comes from nixpkgs. Other machine-local permissions and application state remain outside this repository.

Future changes should preserve the single username source in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and keep the README package inventory synchronized with [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
