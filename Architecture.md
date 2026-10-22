## System Design

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) composes pinned inputs, platform package sets, overlays, and one Home Manager configuration per system. [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) discovers every directory under `apps/`, so adding an app module adds it to the configuration.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["Platform packages"]
  Packages --> Home["home.nix"]
  Apps["apps modules"] --> Home
  Home --> Config["Home Manager configuration"]
  Config --> Switch["Build or switch"]
```

The package overlays and external providers are described in [[External Package Sources]]. The flake passes the selected username, home directory, and filtered AI-agent packages to Home Manager modules.

## Supported Systems

| System | Configuration | Behavior |
|---|---|---|
| `x86_64-linux` | `<username>-x86_64-linux` | Linux packages and data files; host services remain outside Home Manager. |
| `aarch64-darwin` | `<username>-aarch64-darwin` | macOS packages, launchd agents, app bundles, and system-extension placement. |
| `x86_64-darwin` | `<username>-x86_64-darwin` | Intel macOS; unsupported packages are filtered or built through the configured overlay. |

The username is defined once in `flake.nix`. macOS bootstrap rewrites it in a throwaway source copy. During activation, ordinary app bundles go to `~/Applications/Home Manager Apps`; bundles containing system extensions go to `/Applications` so macOS can activate them.
