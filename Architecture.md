## How the configuration fits together

The flake pins stable nixpkgs and Home Manager to the 26.05 release, while selectively importing unstable packages and separate inputs for Claude Desktop, Pi, and `llm-agents.nix`. A local overlay adds packages defined under [`pkgs/`](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs) and exposes selected unstable packages.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["nixpkgs plus local overlay"]
  Packages --> Home["Home Manager configuration"]
  Home --> Targets["Linux and macOS targets"]
  Packages --> Shell["Development shells"]
```

`mkPkgs` imports nixpkgs with unfree packages enabled, then applies the local overlay and Pi overlay. `mkHomeConfiguration` derives the home directory and optional Claude Desktop and Paperclip packages from the target system before loading [`home/home.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).

The flake exports Home Manager configurations, a default Home Manager app, per-system development shells, and the single `username` value used by targets and bootstrap tooling.

## Inputs and package sources

- **nixpkgs 26.05:** primary package set for all supported systems.
- **nixpkgs-unstable:** selectively supplies packages whose stable versions are unsuitable or unavailable.
- **Home Manager 26.05:** evaluates the shared user configuration.
- **Claude Desktop, Pi, and llm-agents.nix:** provide external application packages and overlays; Paperclip is enabled only when the input publishes it for the target system.
- **Local overlay:** packages official binaries, DMGs, and small utilities that are absent from or need a newer version than nixpkgs.
