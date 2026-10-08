## Design

The flake defines one username and derives Home Manager attribute names, home directories, CI values, and bootstrap targets from it. `mkPkgs` imports stable nixpkgs with the local overlay and Pi overlay; selected packages come from nixpkgs-unstable, while AI-agent packages come from `llm-agents.nix`.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Pkgs["Platform package set"]
  Pkgs --> Overlay["Local overlay"]
  Overlay --> Home["Home Manager configuration"]
  Home --> Target["System-specific target"]
  Target --> Apply["Activation package"]
```

The [flake](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes apps, `homeConfigurations`, a username output, and a `just`-only development shell. The Home Manager module applies shared packages and filters platform-limited packages with `lib.meta.availableOn`; macOS-only launch agents and packages are enabled conditionally.

## Supported Systems

| System | Home Manager target | Notable behavior |
|---|---|---|
| x86_64 Linux | `liangliangdai-x86_64-linux` (also the default `liangliangdai`) | Linux-compatible shared packages and desktop tools. |
| aarch64 macOS | `liangliangdai-aarch64-darwin` | Apple Silicon Darwin packages and applications. |
| x86_64 macOS | `liangliangdai-x86_64-darwin` | Intel Darwin packages where pins provide them. |

`llm-agents.nix` packages are included only when that input exposes packages for the selected system; x86_64 Darwin therefore does not receive that package set.
