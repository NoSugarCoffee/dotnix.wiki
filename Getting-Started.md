## Prerequisites

The repository supports Linux and macOS with Nix. macOS bootstrap expects a supported Apple Silicon or Intel Mac and a reachable network; existing installations need a working <code>nix</code> command. The configured account is <code>liangliangdai</code> in the checkout, while bootstrap rewrites the account in a temporary source copy for the current macOS user.

## New macOS machine

Run the remote bootstrap:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

It installs Determinate Nix when necessary, configures mirrors and the daemon proxy, and applies the matching Darwin configuration. If the first run only installs Nix, open a new terminal and run the command again. If Clash is not available, use <code>DOTNIX_DIRECT=1</code> or start Clash Verge as instructed by the script.

## Existing Nix installation

Run the Home Manager app for the target system:

```sh
# Linux
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"

# Apple Silicon
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"

# Intel Mac
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

After <code>just</code> is available, use <code>just switch</code> for later activations. Move an existing <code>~/.zshrc</code> aside before the first switch; machine-local shell additions belong in the untracked <code>~/.zshrc-local</code>.

#### Bootstrap Notes

[scripts/bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) validates Darwin and CPU architecture, installs Determinate Nix if missing, downloads the repository without requiring git, injects <code>$USER</code> and <code>$HOME</code> into a temporary checkout, and selects the matching <code>aarch64-darwin</code> or <code>x86_64-darwin</code> target. It can configure China mirrors and route uncached daemon downloads through the proxy in [lib/proxy.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/lib/proxy.nix).
