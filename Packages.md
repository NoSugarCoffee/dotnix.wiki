## Managed Package Categories

The package table in [`README.md`](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md) is the user-facing inventory. Each [`apps/<name>/`](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) module contributes packages, configuration, activation, or launch services. `home.nix` imports all app directories automatically.

The categories include AI agents, terminal tools, editors, development runtimes, browsers, screen tools, chat, networking, and utilities. Most CLI tools are cross-platform; graphical apps and system integrations use `lib.mkIf`, platform predicates, or package availability checks.

Examples include Kitty/Zellij/ripgrep on both platforms, Chrome and Vicinae on supported macOS hosts, CopyQ on Linux, and Tailscale with a host-managed `tailscaled` on Linux versus an app and CLI on macOS. Obsidian is now provided by [`apps/obsidian/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/obsidian/default.nix) through nixpkgs.

## Platform Selection

Modules omit packages that are absent on the selected system. Optional NoSugarCoffee packages are guarded with `pkgs.nosugarcoffee` availability checks; AI packages are filtered from the systems actually published by `llm-agents`. This keeps Intel macOS from attempting unsupported builds while retaining shared module definitions.
