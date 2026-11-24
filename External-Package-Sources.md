## Sources

Packages absent from stable nixpkgs are consumed from two flake inputs rather than defined in this repository.

| Source | Used for | Platform behavior | Cache |
|---|---|---|---|
| [`llm-agents`](https://github.com/numtide/llm-agents.nix) | Prebuilt AI-agent packages such as Pi, Claude Code, APM, Orca, and Paperclip | Names are filtered by system; Intel macOS receives none when the input has no package | `cache.numtide.com` |
| [`nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | NoSugarCoffee packages and macOS application repacks | Uses published packages where available; the Intel Darwin overlay builds against this flake’s 26.05 base when needed | `nosugarcoffee.cachix.org` |

`flake.nix` exposes the NUR set as `pkgs.nosugarcoffee`. Modules guard optional attributes with availability checks, so a package absent on a target is omitted instead of replaced by a local derivation. The `llmAgentsPackages` list names the AI packages selected from the external input, while Pi is passed separately to the Pi module.

## Cache Configuration

[apps/nix/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) orders the user-level substituters for desktop use and trusts the corresponding signing keys. It includes the Pi, community, Numtide, NoSugarCoffee, and NixOS caches. The daemon must trust the user before user-level substituter ordering affects daemon downloads; macOS bootstrap configures that prerequisite.

The lock file pins the external inputs and their transitive revisions. Updating them is an input update, not a package definition change in this repository.
