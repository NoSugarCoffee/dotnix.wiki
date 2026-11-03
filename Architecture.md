## System Design

The flake in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) pins nixpkgs 26.05, Home Manager 26.05, `pi.nix`, `llm-agents.nix`, and `nur-packages`. It creates one Home Manager configuration per supported system and imports the shared [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), which automatically imports each directory under `apps/`.

The package flow is:

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Overlay["Package overlays"]
  Overlay --> Pkgs["System package set"]
  Pkgs --> Modules["Home Manager modules"]
  Modules --> Activation["Home activation"]
  Activation --> Desktop["Packages and settings"]
```

`llm-agents` supplies selected prebuilt AI-agent packages when available for the target system. The `nur-packages` overlay is exposed as `pkgs.nosugarcoffee`; its own cache is used where available, while Intel macOS falls back to packages built against the stable nixpkgs pin. `nixpkgs-unstable` supplies newer packages such as `macshot`, Cursor, and Codex where needed.

## Supported Systems

| Target | Behavior |
|---|---|
| `x86_64-linux` | Stable nixpkgs packages plus supported agent and NUR packages; Tailscale uses the Linux CLI and host-managed daemon. |
| `aarch64-darwin` | macOS applications, launchd integrations, and the full supported package set. |
| `x86_64-darwin` | Uses stable nixpkgs attributes where unstable cannot evaluate; packages unavailable for Intel are omitted. `macshot` is therefore not installed there. |

The overlay keeps the unstable import inside the non-Intel path because current unstable nixpkgs does not evaluate for `x86_64-darwin`. AI packages missing on a system are skipped rather than locally reimplemented.
