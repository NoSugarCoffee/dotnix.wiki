## System Design

The flake creates one Home Manager configuration for each supported system. Stable nixpkgs or its Darwin branch supplies the base package set; an overlay adds external packages and selected unstable tools. Home Manager then imports every directory in `apps/` and applies shared configuration from [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Overlay["Platform overlay"]
  Overlay --> Packages["Home packages"]
  Packages --> Apps["App modules"]
  Apps --> Home["Home Manager configuration"]
  Home --> Target["Linux or macOS user environment"]
```

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes username, apps, home configurations, pull-request configurations, and development shells. The username is the single account setting; the macOS bootstrap rewrites it in a temporary checkout copy.

## Supported Systems

| System | Behavior |
|---|---|
| `x86_64-linux` | Uses stable nixpkgs; Linux services and CLI packages are selected by module predicates. |
| `aarch64-darwin` | Uses `nixpkgs-darwin`; receives the broadest macOS app and external-package set. |
| `x86_64-darwin` | Uses `nixpkgs-darwin`; avoids unstable evaluation where it is unsupported and skips packages unavailable for Intel. |

On Darwin, Home Manager copies ordinary app bundles to `~/Applications/Home Manager Apps`. Bundles containing system extensions are routed to `/Applications` so macOS can activate them.
