The flake builds Home Manager configurations for `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. A single username in `flake.nix` determines the configuration attribute, home directory, and default `just` target. `home.nix` discovers every directory under `apps/` and imports it as a Home Manager module.

The package graph is split between the stable Nixpkgs pin, an unstable pin for selected newer packages, `pi.nix`, the prebuilt `llm-agents` input, and the project’s `nur-packages` input. Both external package sets retain their own pins so their binary caches can match.

```mermaid
flowchart LR
  Inputs[Flake inputs] --> Overlay[Package overlays]
  Overlay --> Pkgs[Platform package set]
  Pkgs --> Modules[apps modules]
  Modules --> Home[Home Manager configuration]
  Home --> Target[Linux or macOS activation]
```

## Supported Systems

| Target | Behavior |
|---|---|
| `x86_64-linux` | Linux Home Manager profile; Tailscale supplies the CLI and `tailscaled` must be managed by the host OS. |
| `aarch64-darwin` | Apple Silicon macOS profile with macOS applications, launchd integrations, and Darwin-specific package filtering. |
| `x86_64-darwin` | Intel macOS profile; packages absent from the external caches build against the stable 26.05 pin where supported. |

On Darwin, `home.activation.copyApps` routes bundles containing `Contents/Library/SystemExtensions` to `/Applications`, including Tailscale and OBS. Other app bundles remain under the Home Manager application directory.
