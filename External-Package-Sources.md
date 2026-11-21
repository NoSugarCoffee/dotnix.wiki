## Package Flow

`flake.nix` keeps two non-nixpkgs sources separate from the stable package set:

```mermaid
flowchart LR
  Flake["flake inputs"] --> Agents["llm-agents"]
  Flake --> NUR["nur-packages"]
  Agents --> AgentList["Filtered agent packages"]
  NUR --> Namespace["pkgs.nosugarcoffee"]
  AgentList --> Home["Home Manager apps"]
  Namespace --> Home
```

### AI agents

The `llm-agents` input is preferred for agents that nixpkgs does not carry or carries late. `llmAgentsPackages` filters the maintained attribute list against the selected system, so missing platform builds are skipped instead of replaced with local derivations. Its packages are built against the input's own pin and served from `cache.numtide.com`.

### Other missing packages

`nur-packages` is the NoSugarCoffee package set for missing or Linux-only nixpkgs packages, especially macOS application repacks. The overlay exposes it under `pkgs.nosugarcoffee` and filters packages by platform. Its releases are cached at `nosugarcoffee.cachix.org`.

### Cache order

[apps/nix/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) configures Tsinghua and USTC mirrors first, followed by `pi.cachix.org`, `nix-community.cachix.org`, `cache.numtide.com`, `nosugarcoffee.cachix.org`, and `cache.nixos.org`. The bootstrap adds the required system-level mirrors, cache key, and trusted-user setting on macOS.
