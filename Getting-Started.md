## Prerequisites

The flake supports Linux and macOS. A working Nix installation with flakes enabled is required for an existing installation; `nix run` supplies Home Manager for the first switch. `just` is available after activation.

## New macOS Machine

Run the one-line bootstrap from a shell on macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Nix through the Determinate installer when necessary. If Nix was just installed, open a new terminal and run the command again.

## Existing Nix Installation

Use the system-specific Home Manager target for the current account:

```sh
# Linux
nix run .#home-manager -- switch --flake ".#${USER}-x86_64-linux"

# Apple Silicon macOS
nix run .#home-manager -- switch --flake ".#${USER}-aarch64-darwin"

# Intel macOS
nix run .#home-manager -- switch --flake ".#${USER}-x86_64-darwin"
```

After the first switch, `just switch` selects the username and architecture automatically. Move an existing `~/.zshrc` aside before switching because zsh is managed; put machine-local additions in the untracked `~/.zshrc-local`.

## Bootstrap Notes

The [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) checks for Darwin, maps `arm64` or `x86_64` to the matching flake system, downloads the `main` archive without requiring git, and rewrites the single username line to `$USER` in a temporary copy. It then runs the matching Home Manager target and removes the temporary directory on exit.

On mainland-China installations it idempotently adds SJTU, TUNA, and USTC binary-cache mirrors and ensures the account is a trusted user. These steps use `sudo`; the script also restarts `nix-daemon` when daemon configuration changes.
