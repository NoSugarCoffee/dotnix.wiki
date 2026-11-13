## Flake and Home Manager flow

dotnix pins stable `nixos-26.05` nixpkgs, nixpkgs-unstable, Home Manager `release-26.05`, `pi.nix`, `llm-agents.nix`, and `nur-packages` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). The lockfile records exact revisions and nar hashes for reproducible evaluation.

The flake builds each target with stable nixpkgs, the `pi` overlay, and an overlay that exposes NoSugarCoffee packages and selected unstable packages. Home Manager receives the resulting package set plus the account name and home directory, then imports every directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps).

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Package overlays"]
  Overlay --> Pkgs["System package set"]
  Pkgs --> HM["Home Manager configuration"]
  HM --> Target["Linux or macOS home"]
```

`username` is the single source of truth for output names and home paths. The macOS bootstrap script can rewrite it in a throwaway checkout for the current account.

## Supported Systems

| Target | Package/configuration behavior |
|---|---|
| `x86_64-linux` | Default Home Manager target; uses stable nixpkgs plus overlays and Linux services. |
| `aarch64-darwin` | Apple Silicon macOS target; uses macOS packages and launchd configuration. |
| `x86_64-darwin` | Intel macOS target; keeps the 26.05 package attributes where unstable no longer evaluates and builds supported overlay packages locally. |

`llm-agents.nix` packages are selected only when that input provides the target system. Intel macOS therefore skips those agent packages. Platform-specific app placement and activation are handled by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), while each app module owns its package and settings.
