## Prerequisites

The supported fresh-machine path is macOS with a Determinate Nix installation. The script validates Darwin and the CPU architecture, enables `nix-command` and flakes, and applies the matching account/system configuration. Existing Nix installations can use the direct Home Manager commands below.

## New macOS machine

Run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix is installed by that invocation, open a new terminal and run the command again. The script downloads a tarball, rewrites the account in a temporary copy, configures caches and proxy handling, then runs Home Manager.

If no Clash proxy is available, use the documented direct mode:

```sh
env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY -u all_proxy -u ALL_PROXY DOTNIX_DIRECT=1 bash
```

For the piped form, apply `DOTNIX_DIRECT=1` to the receiving `bash` and clear proxy variables for both `curl` and `bash` as shown in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).

#### Bootstrap Notes

[scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) accepts only Darwin, maps `arm64` to `aarch64-darwin` and `x86_64` to `x86_64-darwin`, and refuses a non-Determinate daemon. It installs Nix if missing, then exits so a new shell can reload PATH.

The script downloads without git, runs `scripts/inject-account.sh`, configures China mirrors, the NoSugarCoffee cache, trusted users, and the daemon proxy. With no proxy listening it can install and open Clash Verge first, then stop for a rerun. `DOTNIX_DIRECT=1` skips that gate and clears the daemon proxy configuration.

## Existing Nix installation

Choose the target explicitly:

```sh
# Linux
nix run .#home-manager -- switch --flake .#$(nix eval --raw .#username)-x86_64-linux
# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#$(nix eval --raw .#username)-aarch64-darwin
# Intel macOS
nix run .#home-manager -- switch --flake .#$(nix eval --raw .#username)-x86_64-darwin
```
