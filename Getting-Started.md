## New macOS machine

Run the bootstrap command from the repository README:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

The script installs Determinate Nix if needed, evaluates the configured username, and applies the matching Apple Silicon or Intel Home Manager target. If Nix was newly installed, open a new terminal and run the command again.

## Existing Nix installation

Clone the repository, enter it, and run the target matching the host:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

After the first activation, use `just switch` for normal updates. The checkout must be clean enough for the flake and its local package sources to be visible to Nix.

## Bootstrap Notes

[bootstrap-macos.sh](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) is macOS-only and exits on unsupported architectures. It installs Determinate Nix when `nix` is absent, configures optional mainland-China substituters and trusted users, restarts the Nix daemon when necessary, reads `.#username` with `nix eval --raw`, derives the Darwin architecture, and runs the corresponding Home Manager app target.
