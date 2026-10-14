The flake combines pinned nixpkgs and Home Manager inputs with an overlay for packages that stable nixpkgs does not provide. Home Manager imports every directory under `apps/`, so an app module is added by creating one directory.

```mermaid
flowchart LR
  Inputs["Flake inputs"] --> Systems["System target"]
  Systems --> Pkgs["nixpkgs plus overlays"]
  Pkgs --> Modules["apps modules"]
  Modules --> Home["Home Manager configuration"]
  Home --> Activation["Activation package"]
```

## Flake and Home Manager Design

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines stable and unstable nixpkgs, Home Manager, `pi.nix`, and `llm-agents.nix`. `mkPkgs` applies the local overlay and Pi overlay. The overlay exposes local derivations such as Darwin application repacks and imports selected unstable packages including Cursor, Claude Code, Codex, ChatGPT, and macshot.

The username is a single flake value. It determines Home Manager attribute names and home directories; the macOS bootstrap script rewrites it in a temporary source copy for the current account.

[home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home.nix) imports all app directories, sets the Home Manager state and session path, and implements macOS application copying. Copied ad-hoc-signed apps are re-signed with the local code-signing identity when a login keychain is available.

## Supported Systems

The flake produces configurations for `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`. Linux uses `/home/<username>`; Darwin uses `/Users/<username>`. Packages whose upstream support is narrower are filtered by module or overlay: Android SDK is shared, Bitwarden Desktop is limited to Apple Silicon Darwin, and several GUI repacks are Darwin-only.

`llm-agents.nix` packages are selected only when the requested system exposes them, so unsupported platforms skip those packages rather than using a local substitute.
