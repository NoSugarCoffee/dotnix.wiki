## Flake inputs and outputs

`flake.nix` pins nixpkgs and Home Manager to 26.05, imports unstable selectively, and exposes Home Manager apps, named configurations, development shells, the username attribute, and a local package overlay.

```mermaid
flowchart LR
  Inputs["Pinned inputs"] --> Overlay["Package sets and overlay"]
  Overlay --> Module["Home Manager module"]
  Module --> Targets["Platform configurations"]
  Targets --> Apply["Activation and switch"]
```

`mkPkgs` enables unfree packages and attaches local derivations. `mkHomeConfiguration` derives `/home/<username>` on Linux or `/Users/<username>` on Darwin, then passes the optional Linux Claude Desktop package and identity values to `home/home.nix`.

## Supported systems

The targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. The unnamed configuration is x86_64 Linux; explicit attributes cover both Darwin architectures. The Home Manager module selects Linux packages such as CopyQ, Clash Verge Rev, and OBS, while macOS uses application repacks, Google Chrome, Colima, and macOS utilities. macOS launchd agents start GUI helpers and Colima at login.
