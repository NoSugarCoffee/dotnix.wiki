## Managed Package Categories

The `apps/` directories are Home Manager modules. [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports them automatically, so adding an app module makes its packages and configuration part of the home profile. The current package set covers:

- AI agents and agent tooling, including Codex, Claude Code, Pi, APM, Orca, Paperclip, and supporting CLIs.
- Terminal tools, editors, development runtimes, browsers, screen capture, networking, and desktop utilities.
- macOS-only applications such as Chrome, Colima, Cida, DigUp, Albert, Maccy, Scroll Reverser, and Tailscale's app.
- Linux-only desktop utilities such as CopyQ, while Linux services remain outside this home configuration.

Availability is conditional: modules use platform checks and package existence checks so unsupported packages are skipped instead of being fabricated locally. The managed-package inventory is maintained in the repository [README](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).

## External Package Sources

| Source | Role | Platform behavior | Cache |
|---|---|---|---|
| `nixpkgs` 26.05 | Base packages | All supported systems | `cache.nixos.org` and configured mirrors |
| `nixpkgs-unstable` | Selected newer packages such as macshot, Cursor, and Codex | Not evaluated for Intel macOS in the overlay | Nix substituters |
| `llm-agents` | Prebuilt AI-agent packages listed by `llmAgentsPackages` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) | Packages are selected only when shipped for the target system; no Intel Mac fallback | `cache.numtide.com` |
| `nur-packages` | Packages nixpkgs lacks or ships only for Linux, including application repacks | Prebuilt where supported; Intel Mac builds through the overlay against 26.05 | `nosugarcoffee.cachix.org` |

The flake deliberately does not make these inputs follow the local nixpkgs pin: their binary caches are built against their own pins. [apps/nix/default.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) configures the project, Pi, community, Numtide, and NUR caches.
