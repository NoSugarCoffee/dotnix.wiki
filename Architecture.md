The flake combines pinned Nix inputs, a shared overlay, and Home Manager configurations generated for each supported system. The overlay supplies local packages and selected packages from nixpkgs-unstable; the Home Manager module then selects common and platform-specific packages and settings.

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Overlay["Package overlay"]
  Overlay --> Config["Home Manager configuration"]
  Config --> Linux["x86_64 Linux"]
  Config --> Intel["x86_64 macOS"]
  Config --> Apple["aarch64 macOS"]
  Config --> Activation["Home activation and launch agents"]
```

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines `nixpkgs` and Home Manager 26.05, an unstable nixpkgs input, `pi.nix`, the Claude Desktop flake, and `llm-agents.nix`. It centralizes the username and derives home directories and configuration names from it.

The overlay repackages local applications and imports selected unstable packages such as Cursor, Claude Code, Codex, ChatGPT, and macshot. Optional Paperclip and Claude Desktop packages are added only when the current system provides them.

## Supported Systems

The exported Home Manager targets are:

| Target | Behavior |
| --- | --- |
| `x86_64-linux` | Shared packages plus Linux-only packages such as CopyQ and the Linux Claude Desktop build. |
| `aarch64-darwin` | Shared packages plus the Darwin application repacks, Cida, Orca, and Apple Silicon-only applications. |
| `x86_64-darwin` | Shared packages plus Intel-compatible Darwin repacks; packages without Intel builds are omitted. |

The [Home Manager module](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) also enables macOS launchd agents for Albert, Scroll Reverser, and Colima. The Colima agent starts a user-space Linux VM for the Docker client.
