## System Design

`flake.nix` is the composition root. It pins `nixpkgs` and Home Manager, imports selected unstable packages, adds the `pi.nix` overlay, and exposes local package definitions through one overlay. Each supported system receives a Home Manager configuration from the same `home/home.nix` module.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Package overlays"]
  Overlay --> Config["Home Manager configuration"]
  Config --> Home["Packages and dotfiles"]
  Config --> Activation["Activation scripts"]
  Activation --> Local["Machine-local state"]
```

`mkHomeConfiguration` selects the target system, derives the home directory, and passes optional Linux-only Claude Desktop and platform-compatible Paperclip packages as module arguments. `home/home.nix` then declares packages, files, shell integration, launchd agents, and activation-time setup. The resulting configuration is exposed under `homeConfigurations`, while `apps` and `devShells` provide the Home Manager runner and a minimal `just` development shell.

Source: [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).

## Supported Systems

The flake defines three targets:

| System | Home directory | Platform-specific behavior |
|---|---|---|
| `x86_64-linux` | `/home/liangliangdai` | Linux packages such as CopyQ, Clash Verge Rev, and OBS; Claude Desktop is available when its input provides the target package. |
| `aarch64-darwin` | `/Users/liangliangdai` | macOS repacks and GUI integrations, including Colima, Chrome, Cida, Orca, and platform launch agents. |
| `x86_64-darwin` | `/Users/liangliangdai` | The same macOS module with architecture-compatible package availability; Paperclip is omitted when its input has no package for this system. |

The module branches on `pkgs.stdenv.isLinux` and `pkgs.stdenv.isDarwin`. The username is defined once in `flake.nix`; configuration attribute names, home paths, CI usage, and bootstrap evaluation derive from it.
