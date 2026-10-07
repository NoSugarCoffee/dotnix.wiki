The flake builds Home Manager configurations for one declarative user across Linux and macOS. It combines pinned nixpkgs and Home Manager 26.05 with selected unstable packages, Pi and llm-agents inputs, and a local-package overlay.

## Flake and Home Manager design

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines the username, target systems, overlays, and `homeConfigurations`. Each target imports [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix), passing its platform, home directory, and optional Linux-only Claude Desktop and Paperclip packages. The same package set provides the Home Manager app and a `just` development shell.

The overlay calls local packages with the target package set, imports `pi.nix`, and selectively takes newer tools from `nixpkgs-unstable` (Cursor, Claude Code, Codex, ChatGPT, `macshot`, and Albert). Exact input revisions are pinned in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> PackageSet["nixpkgs plus overlays"]
  PackageSet --> Home["Home Manager module"]
  Home --> Targets["Linux and macOS configurations"]
  Targets --> Profile["User profile and applications"]
```

## Supported Systems

| System | Configuration | Platform behavior |
| --- | --- | --- |
| `x86_64-linux` | `liangliangdai-x86_64-linux` and default `liangliangdai` | Linux-native Clash Verge Rev, OBS, CopyQ, and optional Claude Desktop flake package. |
| `aarch64-darwin` | `liangliangdai-aarch64-darwin` | Darwin repacks, Apple Silicon ChatGPT, and Apple Silicon-only local packages. |
| `x86_64-darwin` | `liangliangdai-x86_64-darwin` | Intel-compatible Darwin repacks; unsupported packages are excluded by metadata. |

The Home Manager module uses platform predicates for packages, launchd agents, macOS app links, Nix garbage collection, and Colima. The username is exposed as `.#username`, allowing bootstrap and CI to derive target names without duplicating it.
