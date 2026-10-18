## Routine Commands

The [`justfile`](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) provides the normal interface:

| Command | Purpose |
|---|---|
| `just switch` | Build and apply the Home Manager configuration for the current user, OS, and architecture. |
| `just build` | Build the configuration without activating it. |
| `just generations` | List Home Manager generations. |
| `just show` | Inspect the flake outputs. |
| `just update` | Update flake inputs and the lock file. |
| `just test` | Run the Python test suite with the CI toolchain. |
| `just nix-proxy` | Configure the Nix daemon to route uncached macOS downloads through Clash; this may require `sudo`. |

Use `just build` to validate changes before `just switch`. The CI build targets mirror the Linux and macOS configurations.

## Nix Garbage Collection

[`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) replaces the default time-based cleanup command with a shared script for systemd and launchd. A weekly timer scans writable user profile directories, keeps the newest two generations of each profile, and then runs `nix-collect-garbage` to remove unreferenced store paths.

The two-generation limit is applied when the weekly job runs. Generations created since the previous run remain rollback targets until that cleanup occurs. Unwritable or missing profile directories are skipped, so the script can operate across the user profile locations used by Home Manager and Nix.

## Configuration Boundaries

Most packages, shell configuration, launch agents, proxy values, and Home Manager activation behavior are declarative. Some state intentionally remains machine-local:

- Git identity and checkout-specific `includeIf` rules stay in the user’s `~/.gitconfig`.
- Local shell overrides belong in the untracked `~/.zshrc-local`.
- Codex and Claude Code settings remain writable; activation manages only selected keys.
- asdf installs and pins language runtimes during activation, while Python is supplied by nixpkgs.
- macOS app placement, signing, privacy grants, and system-extension approval depend on the host’s permissions and login keychain.

The source of truth for the account and target selection is [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); the reusable Home Manager module is [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
