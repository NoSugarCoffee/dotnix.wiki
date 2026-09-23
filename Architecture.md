The flake builds Home Manager configurations from pinned nixpkgs and Home Manager inputs, with selected packages sourced from nixpkgs-unstable or local derivations.

```mermaid
flowchart LR
  A["flake inputs"] --> B["package sets and overlay"]
  B --> C["Home Manager module"]
  C --> D["platform configuration"]
  D --> E["activation package"]
  F["local packages"] --> B
```

`flake.nix` defines the username once, supports `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`, and derives home directories from the target platform. The overlay combines stable nixpkgs, an unstable package set for selected tools, and packages under [pkgs/](https://github.com/NoSugarCoffee/dotnix/tree/main/pkgs).

Home Manager receives `username`, `homeDirectory`, and the Linux Claude Desktop package when available. It imports [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix), which declares shared packages and files, then adds platform-specific packages and launchd agents.

## Supported Systems

| Target | Home directory | Platform behavior |
|---|---|---|
| `x86_64-linux` | `/home/liangliangdai` | Linux packages, including CopyQ, Clash Verge, and OBS |
| `aarch64-darwin` | `/Users/liangliangdai` | macOS repacks, Colima, and launchd agents |
| `x86_64-darwin` | `/Users/liangliangdai` | Darwin module with Intel package sources |

The default Home Manager attribute is the Linux configuration; explicit attributes append the target system.
