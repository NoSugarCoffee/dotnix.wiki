## Common commands

| Command | Effect |
| --- | --- |
| `just switch` | Build and activate the current target, preserving rollback generations. |
| `just build` | Build the target without changing the active generation. |
| `just generations` | List Home Manager generations. |
| `just update` | Update `flake.lock`. |
| `just show` | Print flake outputs. |
| `just test` | Run the repository's Python tests with the CI tool set. |
| `just lint` | Run `statix`, `deadnix`, `nixfmt`, Ruff, and ShellCheck. |

CI builds Linux and macOS Home Manager activation packages, activates into a fresh Linux home, checks activation output for warnings, and runs the key-tool smoke test. New key commands belong in [ci/key-tools.toml](https://github.com/NoSugarCoffee/dotnix/blob/main/ci/key-tools.toml).

## Configuration Boundaries

Most program installation and configuration is declarative: app modules add packages, link config files, and define activation or service behavior. The `apps/` import convention means adding an app normally means adding a directory with `default.nix` and adjacent config.

- Shell setup is managed by the zsh module. Move an existing `~/.zshrc` aside before the first switch; machine-specific shell additions belong in `~/.zshrc-local`.
- Git configuration is managed, but `~/.gitconfig-local` is included conditionally for work-specific identity and remains untracked.
- Codex, Claude Code, and Antigravity settings use managed subsets where the programs must keep writable files. Activation updates declared keys while preserving other user and machine keys.
- asdf installs the configured Go, Node.js, Java, and Maven versions during activation. Python is supplied by nixpkgs. The npm-based Lark CLI and pinned Pi Roam package use the shared asdf Node version.
- macOS app placement and permissions are platform behavior, not per-app symlinks. System-extension bundles are copied to `/Applications`; ordinary bundles go to the Home Manager applications directory.
