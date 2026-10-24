## System Design

dotnix is a flake-backed Home Manager configuration. The flake pins the stable `nixos-26.05` package set, a separate unstable package set for selected newer tools, Home Manager, `pi.nix`, and two external package sources. Each supported system is evaluated independently, then receives one Home Manager configuration importing every directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps).

The main data flow is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["Platform package set"]
  Packages --> Modules["Home Manager modules"]
  Modules --> Config["Home configuration"]
  Config --> Activation["Build or switch"]
  Sources["External package sources"] --> Packages
```

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) creates `pkgs` with the stable set, the `nur-packages` overlay, and the `pi.nix` overlay. Selected packages from `nixpkgs-unstable` are added through the same overlay. The resulting package set is passed to Home Manager together with the account name and home directory.

[`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) discovers app modules dynamically: every directory in `apps/` is imported. Modules contribute packages, configuration files, launch agents, and activation logic. The macOS activation path also routes application bundles with system extensions to `/Applications`; ordinary bundles go to the Home Manager application directory.

The exact input revisions and transitive dependencies are recorded in [`flake.lock`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

## Supported Systems

| System | Home directory | Platform-specific behavior |
|---|---|---|
| `x86_64-linux` | `/home/<username>` | Linux packages and services; host-managed services such as `tailscaled` remain outside Home Manager. |
| `aarch64-darwin` | `/Users/<username>` | macOS applications, launchd agents, app copying, and Apple Silicon package variants. |
| `x86_64-darwin` | `/Users/<username>` | Intel macOS configuration; packages unavailable for Intel are skipped or built through the configured overlay when supported. |

The username is defined once in the flake and used to form the `homeConfigurations` attributes. The macOS bootstrap script can rewrite account-specific lines in a temporary checkout before the first switch.
