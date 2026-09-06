The flake constructs a nixpkgs package set with a local overlay, then passes it to Home Manager with the username, home directory, and optional Linux Claude Desktop package. Separate system attributes select the package set and Home Manager target.

## Design Flow

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["nixpkgs plus local overlay"]
  Packages --> Home["Home Manager module"]
  Home --> Targets["Platform homeConfigurations"]
  Targets --> Switch["home-manager switch"]
```

`home/home.nix` manages the shared environment, platform packages, activation hooks, shell integration, and selected configuration files. The overlay imports selected packages from nixpkgs-unstable when stable is insufficient.

## Supported Systems

| Target | Home path | Platform behavior |
| --- | --- | --- |
| `liangliangdai-x86_64-linux` | `/home/liangliangdai` | Linux packages and Linux Claude Desktop input |
| `liangliangdai-aarch64-darwin` | `/Users/liangliangdai` | Apple Silicon macOS repacks and launch agents |
| `liangliangdai-x86_64-darwin` | `/Users/liangliangdai` | Intel macOS package variants where provided |

The unqualified `liangliangdai` output aliases Linux. See [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).
