Application modules under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) are imported automatically by [home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix). Modules declare packages, configuration files, activation hooks, and launch agents.

## Package Categories

| Scope | Examples |
|---|---|
| Cross-platform | Codex, Claude Code, Pi, terminal tools, Git/GitHub clients, Python, pnpm, just, Android SDK, and Lark CLI |
| macOS-only | ChatGPT, Colima, Chrome, Cida, Bitwarden Desktop, Albert, Maccy, MacShot, and Darwin application repacks |
| Linux-only | CopyQ |
| Overlay or alternate source | Cursor, Claude Code, Codex, ChatGPT, macshot, Scroll Reverser, and local Darwin packages |

The exact managed-package table is maintained in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md). Platform-specific modules use Home Manager conditionals and `lib.meta.availableOn` where appropriate. For example, Android SDK exports `ANDROID_HOME` and `ANDROID_SDK_ROOT`, while Bitwarden Desktop is enabled only for `aarch64-darwin`.

The flake also consumes prebuilt AI-agent packages from [llm-agents.nix](https://github.com/numtide/llm-agents.nix) when the selected system provides them.

Local derivations and their build caveats are listed in [[Local Packages]].
