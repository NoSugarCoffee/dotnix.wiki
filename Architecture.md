## Configuration Flow

The flake imports stable nixpkgs, a Darwin-specific nixpkgs branch, nixpkgs-unstable, Home Manager, [llm-agents.nix](https://github.com/numtide/llm-agents.nix), and [nur-packages](https://github.com/NoSugarCoffee/nur-packages). `mkPkgs` selects the Darwin or Linux base set and applies an overlay for external packages. `mkHomeConfiguration` passes the selected system and account paths into [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

```mermaid
flowchart LR
  Inputs[Flake inputs] --> Packages[Platform package set]
  Packages --> Modules[Home Manager app modules]
  Modules --> Home[home.nix]
  Home --> Config[Home configuration]
  Config --> Switch[Activation or build]
```

The overlay exposes `pkgs.nosugarcoffee`, unstable-only tools such as `macshot` and `code-cursor`, and a `codex` fallback from llm-agents. AI package names are filtered by system availability; `pi` is passed separately because it is absent from Intel macOS.

#### Supported Systems

The declared systems in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) are:

| System | Behavior |
|---|---|
| `x86_64-linux` | Linux base nixpkgs; Home Manager and host services use Linux paths. |
| `aarch64-darwin` | Darwin package set; macOS applications, LaunchAgents, app copying, and system-extension routing are enabled. |
| `x86_64-darwin` | Darwin package set; unstable evaluation is avoided where it cannot evaluate, and unavailable external packages are skipped. |

The flake exports matching Home Manager configurations, a Home Manager app, and a `just` development shell for each system.
