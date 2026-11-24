## Design

dotnix combines pinned Nix inputs with Home Manager modules discovered from `apps/*`. `flake.nix` selects a package set per system, overlays external package namespaces, and creates one Home Manager configuration for each supported target.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["System package set"]
  Packages --> Overlay["Platform overlays"]
  Overlay --> Home["Home Manager configuration"]
  Apps["apps modules"] --> Home
  Home --> Activation["Packages settings and services"]
```

The stable base is `nixpkgs-26.05`; Darwin uses the Darwin branch, while `nixpkgs-unstable` supplies selected newer packages on supported systems. Home Manager follows the stable nixpkgs input. AI-agent packages come from `llm-agents`; other missing packages come from the `nur-packages` overlay.

The configuration exposes `apps`, `homeConfigurations`, `devShells`, and the `username` output. CI and bootstrap use that username output instead of duplicating the account name.

## Supported Systems

| System | Behavior |
|---|---|
| `x86_64-linux` | Stable Linux package set; Home Manager and user services are evaluated for Linux. |
| `aarch64-darwin` | Darwin package set plus supported unstable and external packages; macOS app activation and launchd jobs apply. |
| `x86_64-darwin` | Darwin package set; packages absent from the Intel-compatible inputs are omitted or built through the NUR overlay. `llm-agents` packages such as Pi are skipped when unavailable. |

The `llm-agents` input is intentionally not made to follow this flake's nixpkgs pin, because its binary cache depends on its own locked revisions. The same principle applies to `nur-packages`.
