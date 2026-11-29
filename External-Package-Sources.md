## Package Sources

Packages absent from nixpkgs are supplied by two flake inputs:

| Source | Contents | Availability and cache |
|---|---|---|
| `llm-agents` | Prebuilt AI tools such as APM, Claude Code, Claude Desktop, Grok Bot, Orca, and Pi | Linux and supported Apple Silicon targets; `cache.numtide.com` |
| `nur-packages` | macOS repacks and other packages nixpkgs lacks, under `pkgs.nosugarcoffee` | Apple Silicon and Linux from `nosugarcoffee.cachix.org`; Intel Mac uses the overlay against 26.05 and may build locally |

`flake.nix` filters each source by the selected system. The `llmAgentsPackages` list contains the shared AI packages, while Pi is selected separately when the input exposes it. Modules use optional attributes for packages that are not available on every target.

Neither input follows dotnix’s nixpkgs pin: each is built against its own compatible revisions so its binary cache can be used. Updating the lock file updates these pins; no package definitions belong in this repository.

## Cache Behavior

The Nix module configures the external caches and their trusted keys. On macOS, bootstrap also configures TUNA and USTC mirrors and the daemon proxy when required. A cache miss on Intel macOS is expected to build locally where the source supports it.
