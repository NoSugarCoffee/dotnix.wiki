## Managed Categories

App modules under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) contribute packages and, where needed, configuration or activation logic. The current set covers AI agents, terminal tools, editors, development toolchains, browsers, screen recording, networking, and desktop utilities.

Most CLI tools are shared across Linux and macOS. Examples include Git, GitHub and GitLab CLIs, Docker client, `asdf`, Python, Rust, Ruby, `just`, Android SDK, Kitty, Zellij, Yazi, and agent tools. Darwin adds desktop applications such as Chrome, OBS helpers, Colima, CIDA, DigUp, and Tailscale's GUI. Linux adds utilities such as CopyQ; some applications are unavailable on Intel macOS and are conditionally omitted.

Platform selection is expressed in modules rather than separate package lists. `home.nix` imports every app directory, while modules use Home Manager and package-platform predicates to select compatible packages.

## External Package Sources

| Source | Used for | Distribution |
|---|---|---|
| `llm-agents` | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` | Names are filtered by the target system; Intel macOS is skipped when the source has no packages. |
| `nur-packages` | Packages nixpkgs lacks or ships only for Linux, including macOS repacks | Exposed as `pkgs.nosugarcoffee`; unsupported packages are filtered or omitted. |

See [[External Package Sources]] for overlays, pins, and caches.
