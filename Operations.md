## Daily Commands

Run these from the flake root after `just` is available:

| Command | Purpose |
|---|---|
| `just switch` | Build and activate the current user/system configuration |
| `just build` | Build the activation package without changing the home environment |
| `just show` | Inspect flake outputs |
| `just generations` | List Home Manager generations |
| `just update` | Update all flake inputs and the lockfile |
| `just test` | Run the Python test suite with the CI-compatible shell tools |
| `just nix-proxy` | Configure the macOS Nix daemon to use the configured proxy; requires `sudo` |

The target is derived from `$USER`, CPU architecture, and operating system. `scripts/local-flake.sh` creates a temporary account-adjusted flake when the checkout account differs from the configured username.

## Applying Changes

Use `just build` to evaluate and build before activation. Use `just switch` for the normal update path; Home Manager then links configuration files, runs activation steps, updates scheduled jobs, and refreshes macOS application placement. Inspect or roll back generations with the Home Manager command exposed by `just generations` and the standard Home Manager generation tools.

Flake updates are also opened as automated pull requests. CI evaluates Linux and macOS closures and lint checks before the update can merge.

## Managed and Local Settings

The repository manages packages and program configuration, while state that must vary by machine remains writable or local. Git identity is kept in the user’s machine-local Git configuration. The shell is declarative, with additional local shell settings kept outside the managed file. Claude Code and Codex settings are seeded and selectively merged: only keys declared by the repository are reset, so user state remains writable.

Codex’s managed keys are `model = "gpt-6.2-sol"`, `approval_policy = "never"`, `sandbox_mode = "danger-full-access"`, file-backed MCP OAuth credentials, and disabled memories. Claude settings similarly manage selected model, proxy, and UI behavior. asdf runtimes are pinned and installed during activation, while Python and Rust tools come from nixpkgs.

#### Configuration Boundaries

Platform-specific behavior is intentional. macOS uses launchd, app-bundle placement, system-extension routing, and a daemon proxy path; Linux uses systemd user jobs where configured and expects services such as Docker or Tailscale’s daemon to be host-managed. Nix garbage collection runs weekly and retains the newest two generations of writable profiles.

The `dotnix` boundary covers installed programs, their settings, and bundled skills. Agent instructions, authored skills, hooks, and MCP server lists belong to the separate `dotai` project.
