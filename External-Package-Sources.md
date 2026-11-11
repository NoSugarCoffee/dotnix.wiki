## Package Sources

Packages unavailable in stable nixpkgs are supplied by two flake inputs rather than local package definitions:

| Source | Role | Platform and cache behavior |
|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | Prebuilt AI-agent packages listed in `llmAgentsPackages`: APM, ccstatusline, Claude Code, Claude Desktop, Grok Bot, Orca, and Paperclip. | Only names shipped for the selected system are included. Its builds use the input's own nixpkgs pin and `cache.numtide.com`. Intel macOS has no packages from this source. |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships only for Linux, especially macOS application repacks. | Published builds are consumed as `pkgs.nosugarcoffee` on supported systems and cached at `nosugarcoffee.cachix.org`. Intel macOS uses the overlay against the repository's 26.05 nixpkgs when necessary. |

The flake deliberately does not make either input follow this repository's nixpkgs revision: matching each source's own package pin is needed for its binary cache. Update both through `nix flake update`.

## Substituters

Home Manager writes the user substituter order with the China mirrors first, followed by Pi, nix-community, Numtide, NoSugarCoffee, and `cache.nixos.org`. The daemon must trust the user for these settings to take effect. macOS bootstrap adds the required trusted-user and system-level cache configuration.
