## Flake composition

The flake pins stable `nixpkgs` and Home Manager to 26.05, uses the darwin-specific 26.05 branch for macOS, and imports unstable only for selected packages. `homeConfigurations` is generated for each supported system and passes platform package selections plus the username and home directory to [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Overlay["System overlay"]
  Overlay --> Packages["Home packages"]
  Packages --> Apps["apps modules"]
  Apps --> Home["Home Manager configuration"]
  Home --> Activation["Activation and services"]
```

`home.nix` imports every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), so each app module can contribute packages, configuration, launch agents, and activation behavior. Shared helpers live under [`lib/`](https://github.com/NoSugarCoffee/dotnix/tree/main/lib).

The overlay exposes `pkgs.nosugarcoffee` from the external NUR input, selects `macshot` and `code-cursor` from unstable where appropriate, and prefers the `codex` build from `llm-agents`.

## Supported Systems

### x86_64-linux

Uses stable `nixpkgs`, with Linux services such as systemd user units. Packages unavailable on Linux are omitted by their app modules.

### aarch64-darwin

Uses `nixpkgs-darwin`; macOS application bundles are copied by the activation logic, and system-extension bundles are routed to `/Applications`.

### x86_64-darwin

Uses `nixpkgs-darwin` and keeps the 26.05 package attributes where unstable has no Intel macOS evaluation. The overlay skips unsupported `llm-agents` packages and omits unavailable packages such as `macshot`.
