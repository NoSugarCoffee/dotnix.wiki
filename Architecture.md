## System Design

dotnix combines stable nixpkgs, Home Manager, the `pi` overlay, `llm-agents`, and `nur-packages` into one Home Manager configuration. `flake.nix` creates a package set per target system, adds the overlays, imports every app module through [`home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix), and exposes both Home Manager apps and activation packages.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Packages["System package set"]
  Packages --> Overlay["Overlays"]
  Overlay --> Home["Home Manager configuration"]
  Apps["apps modules"] --> Home
  Home --> Activation["Activation package"]
  Activation --> User["Managed home"]
```

`llm-agents` supplies selected AI-agent packages from its own pinned package set. `nur-packages` supplies packages nixpkgs lacks or does not build for a target, including application repacks. Their caches are kept independent because cache hits depend on their own nixpkgs revisions.

## Supported Systems

The flake evaluates three systems:

| System | Behavior |
|---|---|
| `x86_64-linux` | Linux Home Manager configuration; the `username` shorthand points here. |
| `aarch64-darwin` | Apple Silicon macOS configuration, including supported GUI applications and macOS activation. |
| `x86_64-darwin` | Intel macOS configuration; packages unavailable for Intel are skipped or built through the compatible overlay path. |

The unstable nixpkgs import is kept inside the non-Intel path for packages such as newer `macshot`, `code-cursor`, and `codex`. `llm-agents` package names are selected only when the input publishes them for the current system.
