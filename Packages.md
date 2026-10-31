## Package Categories

Each directory under [`apps/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. The modules cover AI agents, terminals, editors, development tools, browsers, screen capture, networking, utilities, and platform integration. The authoritative user-facing inventory is the managed-packages table in [`README.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).

Most CLI tools are shared across Linux and macOS. Examples include Git, Nix, shells, terminal tools, language toolchains, AI clients, and network utilities. macOS-specific modules add GUI applications and integrations such as Colima, CocoaPods, Chrome, macOS launch agents, Tailscale’s app, and input or window utilities. Linux-only behavior includes the CopyQ module and the Linux Tailscale daemon package.

Modules filter packages using platform predicates or package availability checks, allowing a single import graph to serve all three targets. macOS application bundles are copied by the shared activation logic; system-extension bundles go to `/Applications`, while ordinary bundles go to `~/Applications/Home Manager Apps`.

## External Package Sources

Packages not provided by the pinned nixpkgs release are documented on [[External Package Sources]]. AI-agent packages are selected centrally in `llmAgentsPackages`; other missing packages are accessed as `pkgs.nosugarcoffee.<name>` and guarded with availability checks.
