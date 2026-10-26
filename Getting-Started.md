## New macOS machine

The bootstrap script is intended for a new Mac and does not require a clone or Git. It installs Determinate Nix when absent, downloads the repository tarball, injects the current account into a temporary copy, and applies the architecture-specific configuration.

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If Nix was installed by that run, open a new terminal and run the command again. If the configured proxy is unavailable, bootstrap installs and opens Clash Verge first; import a subscription, select a node whose mixed port matches `lib/proxy.nix`, and rerun.

To bypass proxy setup, use `DOTNIX_DIRECT=1` and clear inherited proxy variables when necessary:

```sh
env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY -u all_proxy -u ALL_PROXY \
  curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | \
  env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY -u all_proxy -u ALL_PROXY DOTNIX_DIRECT=1 bash
```

## Existing Nix installation

From a checkout, select the username exported by the flake and the target system:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
```

Use `x86_64-darwin` for Intel Macs. Once `just` is available, `just switch` selects the current user and platform automatically.

#### Bootstrap Notes

Bootstrap accepts only Darwin hosts and maps `arm64` to `aarch64-darwin` and `x86_64` to `x86_64-darwin`. It requires the Determinate daemon on an existing installation, adds cache mirrors and trusted-user configuration, and waits for the daemon before continuing.

It downloads a throwaway tarball copy, rewrites the username and home directory with `scripts/inject-account.sh`, then uses the current account's target. The temporary directory is removed on exit.

The daemon routes uncached downloads through the proxy configured in `lib/proxy.nix`. `DOTNIX_DIRECT=1` skips or removes that routing. The script may stop after opening an initial Clash Verge bundle when no proxy is listening.
