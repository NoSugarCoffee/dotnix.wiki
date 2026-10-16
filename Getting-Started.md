## Prerequisites

A macOS bootstrap requires an account with administrator access, an internet connection, and a supported Apple Silicon or Intel Mac. The script installs Determinate Nix when Nix is absent. Existing Nix installations must be Determinate Nix because the bootstrap configures its daemon through `/etc/nix/nix.custom.conf`.

For an existing installation, ensure flakes and the Nix command are enabled. A checkout also needs `just` for the usual workflow.

## New macOS machine

Run the bootstrap command:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was newly installed, open a new terminal and run it again. The script detects the architecture, downloads the repository as a tarball, injects `$USER` and `$HOME` into a temporary copy, configures binary-cache mirrors and trusted-user access, then applies the matching Darwin target.

By default, uncached daemon downloads use the proxy configured in [lib/proxy.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix). If no proxy is available, bootstrap can install and open Clash Verge first, then stop so a subscription and node can be selected. Re-run after the proxy is ready. Use `DOTNIX_DIRECT=1` when downloads should go directly; clear inherited proxy variables when using the piped command.

## Existing Nix installation

From a checkout, select the target matching the host:

```sh
# Linux
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"

# Apple Silicon
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"

# Intel Mac
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After the first switch, use `just switch` for routine updates. Move an existing `/.zshrc` aside before activation; machine-local shell additions belong in the untracked `/.zshrc-local`.

#### Bootstrap Notes

The implementation is in [scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh). It validates Darwin and the CPU architecture, enables `nix-command` and flakes through `NIX_CONFIG`, checks for the Determinate daemon, and waits for daemon availability before building.

The script prefers the proxy helper beside a local script checkout and otherwise uses the helper from the downloaded tarball. Its cleanup trap removes the temporary source after the switch. The fork-specific repository and branch are defined near the top of the script; account-specific configuration is injected by [scripts/inject-account.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/inject-account.sh).
