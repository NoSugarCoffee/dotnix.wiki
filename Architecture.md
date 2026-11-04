## Flake and Home Manager design

The flake pins nixpkgs and Home Manager to the 26.05 release line, then layers the `pi`, `llm-agents`, and `nur-packages` inputs through a platform-aware package import. `home.nix` imports every directory under `apps/`, so an app module owns its packages, configuration, launch agents, and activation behavior.

The `username` value in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) is the account source of truth. Each system gets a Home Manager configuration with a matching home directory; bootstrap can rewrite the account in a temporary source copy.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Platform package overlay"]
  Overlay --> Packages["Home Manager package set"]
  Packages --> Modules["apps modules"]
  Modules --> Home["home.nix"]
  Home --> Config["Home Manager configuration"]
  Config --> Switch["Build or switch"]
```

## Supported Systems

| System | Behavior |
|---|---|
| `x86_64-linux` | Linux Home Manager configuration and Linux-native packages. |
| `aarch64-darwin` | Apple Silicon macOS configuration, app copying, launchd integration, and macOS-only apps. |
| `x86_64-darwin` | Intel macOS configuration evaluated against nixpkgs 26.05; unstable-only attributes such as `macshot` are omitted. |

The unstable nixpkgs import is deliberately kept out of the Intel macOS evaluation path because that platform is no longer supported there. The `macshot` module also checks availability before adding the package.
