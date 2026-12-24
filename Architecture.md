## Design

dotnix builds Home Manager configurations from a flake. `flake.nix` selects the package set by system, adds overlays for packages outside the stable nixpkgs release, and passes the selected packages and account paths to [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Home Manager imports every directory under `apps/`, making each app module responsible for its packages, configuration, activation, and services.

The flake uses nixpkgs 26.05 for Linux and a Darwin-specific 26.05 branch for macOS. `nixpkgs-unstable` supplies newer packages such as macshot and code-cursor where needed. The `llm-agents` and `nur-packages` inputs remain on their own pins so their binary caches match.

```mermaid
flowchart LR
  I[Flake inputs] --> O[System overlays]
  O --> P[Selected package set]
  P --> H[Home Manager configuration]
  H --> A[apps modules]
  A --> G[Activation and user environment]
```

## Supported Systems

| System | Home path | Notable behavior |
|---|---|---|
| `x86_64-linux` | `/home/<user>` | Linux packages and user services; selected desktop apps such as CopyQ |
| `aarch64-darwin` | `/Users/<user>` | Native Apple Silicon apps, launchd agents, and macOS app copying |
| `x86_64-darwin` | `/Users/<user>` | Intel-compatible subset; packages absent from upstream are skipped or built through the fallback overlay |

AI-agent packages are included only when `llm-agents` publishes them for the selected system. Intel macOS deliberately does not receive packages unavailable for that platform.
