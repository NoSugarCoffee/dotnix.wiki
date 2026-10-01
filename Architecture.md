## System Design

The flake imports nixpkgs, Home Manager, flake-utils, the Pi overlay, and optional package sources. It builds a system-specific nixpkgs set, applies the local package overlay, and passes platform-aware arguments into the shared Home Manager module.

~~~mermaid
flowchart LR
  I["Flake inputs"] --> P["System package set"]
  L["Local packages"] --> P
  P --> H["Home Manager module"]
  H --> T["Platform target"]
  T --> O["Packages and activation"]
~~~

The local overlay exposes Darwin repacks and custom tools, while selected unstable packages provide newer tools such as Cursor, Codex, Claude Code, ChatGPT, macshot, and Albert. The Home Manager module selects Linux or Darwin packages and configures activation scripts, files, launchd agents, and package-specific runtime setup.

The username is declared once in flake.nix; configuration names, home paths, CI values, and bootstrap target names derive from it.

## Supported Systems

| System | Home target | Notable behavior |
|---|---|---|
| x86_64-linux | liangliangdai-x86_64-linux | Linux packages, Linux Claude Desktop, CopyQ, native OBS and Clash Verge |
| aarch64-darwin | liangliangdai-aarch64-darwin | Apple Silicon macOS packages and ChatGPT desktop |
| x86_64-darwin | liangliangdai-x86_64-darwin | Intel macOS packages; no ChatGPT desktop output |

The bare liangliangdai Home Manager configuration aliases x86_64-linux. Darwin-only applications are supplied by local repacks; Linux-only packages are guarded by platform conditionals.

Sources: [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix), [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
