## System Design

The flake keeps stable packages, Darwin-specific packages, and unstable packages as separate inputs, then composes them into platform-aware Home Manager configurations. `home.nix` imports every module under `apps/`, so an app directory is the unit of installation and configuration.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Overlay["Platform overlay"]
  Overlay --> Pkgs["Selected package set"]
  Pkgs --> HM["Home Manager configuration"]
  HM --> Activation["Packages, settings, services"]
  Activation --> Home["User environment"]
```

`flake.nix` exposes one Linux and two Darwin configurations, plus matching development shells. The username is a single flake output; bootstrap can rewrite it in a temporary checkout for a new account.

The `llm-agents` input supplies prebuilt AI-agent packages where available. `nur-packages` supplies NoSugarCoffee’s repacks and other packages absent from nixpkgs. Intel macOS uses the 26.05 package set for the overlay fallback because current unstable evaluation does not support that platform.

## Supported Systems

| Target | Base packages | Notable behavior |
|---|---|---|
| `x86_64-linux` | nixpkgs 26.05 | Linux Home Manager configuration; host owns services such as `tailscaled`. |
| `aarch64-darwin` | nixpkgs-darwin 26.05 | Full Darwin app support and llm-agents packages. |
| `x86_64-darwin` | nixpkgs-darwin 26.05 | Uses stable attributes where unstable cannot evaluate; unsupported agent packages are skipped. |

On macOS, Home Manager copies application bundles to the user Applications directory, routing bundles with system extensions to `/Applications` when possible.
