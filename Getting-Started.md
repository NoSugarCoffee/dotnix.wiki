## Existing Nix installation

From a checkout, select the configuration matching the host:

```sh
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-linux"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-aarch64-darwin"
nix run .#home-manager -- switch --flake ".#$(nix eval --raw .#username)-x86_64-darwin"
```

The flake's `username` is the default checkout account. Forks should change it in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix); the bootstrap script rewrites that line in a temporary source copy for the current macOS user.

## Bootstrap Notes

On a new Mac, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script downloads the repository into a temporary directory, installs Determinate Nix when needed, evaluates the username and target architecture, and runs Home Manager. If Nix was just installed, open a new terminal and run the command again.

The script checks the configured local proxy before uncached downloads. If no proxy is listening, it may open the managed Clash Verge bundle or install and open a temporary store copy, then asks for a node and a matching mixed port before retrying. Set `DOTNIX_DIRECT=1` to remove the proxy route and proceed directly; clear inherited proxy variables when the current shell still points at a dead proxy.

The bootstrap also ensures the macOS Nix daemon trusts the configured substituters. After the first switch, grant the requested Accessibility and Screen Recording permissions and approve Tailscale if installed.
