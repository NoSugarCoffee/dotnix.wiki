## Managed Package Categories

Application modules in [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) declare packages and settings. The README is the authoritative managed-package inventory. Broad categories include AI agents, terminal tools, editors, development toolchains, browsers, screen capture, networking, and desktop utilities.

Most command-line tools are shared across systems. macOS-only entries include Chrome, Ego Lite, JetBrains Air, Pulsar, Colima, CocoaPods, and several application bundles; Linux receives Linux-specific service integration such as the host-managed Tailscale daemon.

Recent modules also manage Chrome external extensions for every Chrome profile and install Pi extensions during activation. These settings remain declarative while the applications themselves stay writable where their tools require it.

## External Package Sources

Packages absent from stable nixpkgs are consumed from dedicated flake inputs rather than defined locally.

| Source | Use | Platform behavior |
|---|---|---|
| [`llm-agents`](https://github.com/numtide/llm-agents.nix) | AI-agent binaries such as Claude Code, APM, ccstatusline, Claude Desktop, Grok Bot, Orca, and Paperclip | Missing systems are skipped; Intel macOS has no packages from this input |
| [`nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | macOS repacks and other packages nixpkgs lacks | Uses `pkgs.nosugarcoffee`; builds supported Intel-Mac packages locally through the overlay |

The caches are `cache.numtide.com` for `llm-agents` and `nosugarcoffee.cachix.org` for NoSugarCoffee packages. Their own nixpkgs pins are retained so binary-cache hits remain possible.
