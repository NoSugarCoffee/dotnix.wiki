## Design

The flake imports stable nixpkgs 26.05, Home Manager 26.05, `pi.nix`, `llm-agents.nix`, and `nur-packages`. `mkPkgs` enables unfree packages and applies the NoSugarCoffee and Pi overlays; selected tools such as `macshot`, `code-cursor`, and `codex` come from nixpkgs-unstable.

Each system is passed to `mkHomeConfiguration`, which computes the Darwin/Linux home path and filters the requested `llm-agents` package names to those actually available for that system. Home Manager then evaluates [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

```mermaid
flowchart LR
  Inputs[Flake inputs] --> Pkgs[System package set]
  Pkgs --> Modules[Home Manager modules]
  Modules --> Config[Home configuration]
  Config --> Activation[Packages files and launch agents]
```

`home.nix` imports every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), so an app module is added by creating a directory. Shared activation logic handles macOS application placement and signing.

## Supported Systems

| Target | Home path | Notable behavior |
|---|---|---|
| `x86_64-linux` | `/home/<user>` | Linux packages; Tailscale includes its daemon and CLI. |
| `aarch64-darwin` | `/Users/<user>` | macOS apps, launch agents, system-extension placement, and Apple Silicon caches. |
| `x86_64-darwin` | `/Users/<user>` | macOS configuration; packages unavailable from upstream caches build locally where supported. |

`llm-agents.nix` packages are selected only on systems where that input publishes them; Intel macOS therefore skips those packages. The NoSugarCoffee overlay filters packages by platform and falls back to building against nixpkgs 26.05 when its own package set has no Intel build.
