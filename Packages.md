The [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) directory is the package inventory: each directory is imported automatically by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Modules cover shared CLI and development tools, AI agents, terminal tools, and platform-specific desktop applications.

The managed set includes Git and GitHub tooling, Docker clients, asdf runtimes, Python, Ruby, Android SDK, pnpm, just, kitty, zellij, zoxide, yazi, Codex, Claude Code, Pi, and other AI tools. macOS-only modules include Colima, ChatGPT, JetBrains Air, Pulsar, Chrome, Tailscale’s app, Albert, Maccy, Scroll Reverser, Cida, DigUp, and macOS repacks. Linux-only behavior includes CopyQ and the Tailscale daemon path.

Platform guards in each module and the flake’s system-filtered package lists prevent unsupported packages from entering a configuration. The README’s [managed package table](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md#managed-packages) is the user-facing inventory.

## External Package Sources

Packages unavailable in stable nixpkgs come from two flake inputs:

| Source | Use | Cache and platform behavior |
|---|---|---|
| [llm-agents.nix](https://github.com/numtide/llm-agents.nix) | <code>apm</code>, <code>ccstatusline</code>, <code>claude-code</code>, <code>claude-desktop</code>, <code>grok-bot</code>, <code>orca</code>, and <code>paperclip</code> | Prebuilt packages from <code>cache.numtide.com</code>; no Intel macOS package set |
| [NoSugarCoffee/nur-packages](https://github.com/NoSugarCoffee/nur-packages) | Non-AI packages nixpkgs lacks, especially macOS app repacks | Cached at <code>nosugarcoffee.cachix.org</code>; Intel macOS uses the overlay against nixpkgs 26.05 when needed |

The <code>llmAgentsPackages</code> list and <code>pkgs.nosugarcoffee</code> namespace are wired in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). Updating the lock file makes new upstream package revisions available; no package derivations belong in this repository.
