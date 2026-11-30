## Package sources outside nixpkgs

Packages missing from nixpkgs, or available there only for Linux, come from two flake inputs. They are consumed as prebuilt packages when the selected system is supported; this repository does not add local `package.nix` definitions.

| Source | Role | Systems and behavior | Cache |
|---|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | AI agents such as APM, ccstatusline, Claude Code, Claude Desktop, Grok Bot, Orca, and Pi | Linux and `aarch64-darwin`; no `x86_64-darwin` packages | `cache.numtide.com` |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | Packages nixpkgs lacks or ships Linux-only, including macOS repacks | Uses its package set where available; Intel macOS falls back to its overlay against the repository's 26.05 nixpkgs | `nosugarcoffee.cachix.org` |

`flake.nix` keeps both inputs on independent revisions because their caches are built against their own dependency pins. The `llm-agentsPackages` list filters names missing from the selected system, while Pi is selected separately through `piPackage`. The NUR overlay is exposed as `pkgs.nosugarcoffee` and modules guard optional attributes with platform checks.

The current lock pins `llm-agents` to `e9bd8390` and `nur-packages` to `6b758e93`. Run `nix flake update` (or `just update`) to advance them together with the other inputs, then build before switching.

## Binary cache configuration

[apps/nix/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) orders the configured substituters for the managed Nix installation. It includes the agent and NUR caches above, plus the Pi, nix-community, and upstream Nix caches. The daemon must trust the user for user-level substituter settings to apply; macOS bootstrap configures that prerequisite.
