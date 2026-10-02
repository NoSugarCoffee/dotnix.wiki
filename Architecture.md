## Overview

`flake.nix` is the composition root. It pins stable `nixpkgs` and Home Manager, imports additional flakes, and exposes Home Manager configurations, a Home Manager app, and a development shell for each supported system. `flake.lock` records the exact revisions used by those inputs.

The configuration is assembled in this order:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Packages["nixpkgs plus overlays"]
  Packages --> Home["Home Manager module"]
  Home --> Config["System-specific home configuration"]
  Config --> Switch["Activation or build"]
```

## Flake inputs and overlays

The stable `nixpkgs` input follows the `nixos-26.05` branch, while `nixpkgs-unstable` supplies packages that need newer releases. Home Manager follows the matching `release-26.05` branch and reuses the stable `nixpkgs`. The `pi` input contributes its overlay, and `llm-agents.nix` supplies `paperclip` where that input publishes a package. The Claude Desktop Linux flake keeps its own compatible nixpkgs pin because its build still uses the removed `nodePackages.asar` interface.

`localPackagesOverlay` adds packages under `pkgs/`, including Darwin application repacks and cross-platform prebuilt tools. It also imports selected packages from unstable (`albert-darwin`, `macshot`, `code-cursor`, `claude-code`, `codex`, and `chatgpt`) and applies a fixup to `scroll-reverser` to remove AppleDouble files from the app bundle.

## Configuration selection

The username is declared once as `liangliangdai`. The flake derives the Home Manager username, home directory, configuration attribute names, and bootstrap target from it. `mkHomeConfiguration` selects the platform package set, computes `/Users/<username>` for Darwin or `/home/<username>` for Linux, and passes optional Claude Desktop and Paperclip packages only when the current system provides them.

The outputs expose the default Linux configuration plus explicit `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin` configurations. The `justfile` and bootstrap script select the matching attribute for the current machine.

## Supported Systems

| System | Home directory | Platform-specific behavior |
| --- | --- | --- |
| `x86_64-linux` | `/home/liangliangdai` | Uses Linux packages such as CopyQ, Clash Verge Rev, OBS Studio, and the Linux Claude Desktop package when available. |
| `aarch64-darwin` | `/Users/liangliangdai` | Uses Darwin application repacks and additionally installs the ChatGPT desktop app. |
| `x86_64-darwin` | `/Users/liangliangdai` | Uses the same Darwin package set, without the Apple Silicon-only ChatGPT package. |

Linux-only and Darwin-only packages are selected with `lib.optionals`, so one configuration does not attempt to install artifacts for another platform.
