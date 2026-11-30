## Flake inputs and evaluation

dotnix is a flake whose outputs are Home Manager configurations, apps, and a development shell. `flake.nix` imports the regular 26.05 nixpkgs branch for Linux, the Darwin-specific 26.05 branch for macOS, and nixpkgs-unstable only for selected packages. Home Manager follows the main nixpkgs input; `llm-agents` and `nur-packages` retain their own pins so their binary caches match.

The evaluation path from a system target to an activated profile is:

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Overlay["Package overlay"]
  Overlay --> Pkgs["System package set"]
  Pkgs --> HM["Home Manager module"]
  HM --> Config["Home configuration"]
  Config --> Activation["Activation package"]
```

The lock file records the evaluated revisions. The current lock includes `nixpkgs` and `nixpkgs-unstable` at `d9479961`, Home Manager at `6480d7d8`, `nixpkgs-darwin` at `54a944dd`, `llm-agents` at `e9bd8390`, and `nur-packages` at `6b758e93`.

See [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) and [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

## Home Manager composition

`home.nix` discovers every directory under `apps/` and imports it as a module. Each module can contribute packages, configuration files, launch agents, activation logic, or platform conditions. The selected `pkgs` set receives the extra overlay before it is passed to Home Manager.

## Supported Systems

The flake exposes configurations for:

| System | Configuration | Notable behavior |
|---|---|---|
| `x86_64-linux` | `username-x86_64-linux` and the default `username` output | Uses the 26.05 Linux package set; Linux services such as systemd user units are available. |
| `aarch64-darwin` | `username-aarch64-darwin` | Uses `nixpkgs-darwin`; macOS app placement, launchd agents, and Apple Silicon packages apply. |
| `x86_64-darwin` | `username-x86_64-darwin` | Uses `nixpkgs-darwin`; Intel-specific overlay fallbacks build selected packages against 26.05. |

`llm-agents` supplies packages on Linux and Apple Silicon but has no Intel-macOS package set. The module therefore skips unavailable agent packages; `macshot` is also omitted on Intel when it is unavailable from the stable package set. See [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix).
