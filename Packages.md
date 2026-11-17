## Managed Package Categories

The `apps/` directory is imported automatically by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Modules cover AI agents, terminal tools, editors, development toolchains, browsers, screen capture, networking, and desktop utilities. The README is the authoritative inventory of current packages and platform placement.

Most CLI tools are shared across Linux and macOS. macOS-only modules include GUI applications such as Chrome, Albert, Maccy, and macshot; Linux-only utilities include CopyQ. Colima supplies the Docker VM on macOS, while Linux uses the host Docker service. Tailscale is an application on macOS and CLI plus daemon packages on Linux.

Application bundles are copied during macOS activation. Bundles containing `Contents/Library/SystemExtensions` are routed to `/Applications`; other bundles go to `~/Applications/Home Manager Apps`. This allows system extensions such as Tailscale, OBS, and Cua Driver to activate correctly.

The configuration also manages asdf runtimes, Nix garbage collection, zsh, Kitty, Zellij, browser extensions, and selected writable settings for agent tools.

Source: [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps), [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).
