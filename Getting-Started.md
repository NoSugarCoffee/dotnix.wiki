## Prerequisites

The configuration targets Linux and macOS. A macOS bootstrap requires network access and a supported Apple architecture. Existing Nix installations can use the flake directly; Home Manager is invoked through the flake app, so a separate global Home Manager installation is not required.

## First Switch

For a new macOS machine, run:

```sh
curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash
```

If the installer added Nix during that command, open a new terminal and run the command again. The script evaluates the username from the flake and selects the matching Darwin target.

With Nix already available, use the target for the current platform:

```sh
# Linux
nix run .#home-manager -- switch --flake .#liangliangdai

# Apple Silicon macOS
nix run .#home-manager -- switch --flake .#liangliangdai-aarch64-darwin

# Intel macOS
nix run .#home-manager -- switch --flake .#liangliangdai-x86_64-darwin
```

## Bootstrap Notes

The [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) validates that it is running on macOS, installs Determinate Nix when needed, configures the project’s optional mainland-China substituters, evaluates `.#username`, and invokes the corresponding Home Manager app. The repository is fetched by the Nix command, so a local clone is not required for the bootstrap path.

On subsequent days, enter a checkout and run `just switch`. Move an existing hand-written `~/.zshrc` aside before the first switch because Home Manager manages zsh.
