## Package Categories

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. `home.nix` imports these modules automatically, so adding an application normally means adding one directory with a `default.nix` module and any adjacent configuration files.

The managed inventory is grouped as follows:

| Category | Examples |
| --- | --- |
| AI agents | Codex, Claude Code, Pi, APM, Claude Desktop, Orca, Paperclip, ccstatusline, CUA Driver, Bitwarden Agent Access |
| Terminal | Kitty, Zellij, Zoxide, Yazi, ripgrep, Nix zsh completions |
| Development | Git, GitHub and GitLab CLI, Docker client, asdf, pnpm, Python, Rust, Ruby, Just, Android SDK |
| Desktop and browsers | IntelliJ IDEA, Cursor, Pulsar, Chrome, Ego Lite, OBS, macshot |
| Networking and utilities | Clash Verge Rev, Tailscale, inetutils, Albert, Maccy, Scroll Reverser, Cida, DigUp, CopyQ |

Modules use `lib.optional` and platform predicates when a package is unavailable on a target. For example, macOS-only applications and Linux-only utilities are omitted from incompatible configurations. The former JetBrains Air module has been removed; IntelliJ IDEA remains the managed JetBrains editor.

## External Package Sources

Packages not supplied by the selected nixpkgs revision are consumed from flake inputs rather than defined locally in this repository.

| Source | Used for | Platform behavior | Cache |
| --- | --- | --- | --- |
| [llm-agents.nix](https://github.com/numtide/llm-agents.nix) | Prebuilt AI-agent packages listed by `llmAgentsPackages` in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) | Missing system attributes are skipped; Intel macOS has no builds | `cache.numtide.com` |
| [nur-packages](https://github.com/NoSugarCoffee/nur-packages) | NoSugarCoffee packages and macOS repacks | Uses published system packages where available; Intel macOS builds against the 26.05 pin | `nosugarcoffee.cachix.org` |

The local flake exposes the latter under `pkgs.nosugarcoffee`. Update both sources through `nix flake update`; do not add a `package.nix` to this repository.
