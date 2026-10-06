## Overview

dotnix is a flake-backed Home Manager configuration. The flake pins stable nixpkgs and Home Manager to the 26.05 release, adds selected unstable packages, and exposes reproducible Home Manager targets for Linux and both Intel and Apple Silicon macOS.

The main evaluation path is:

```mermaid
flowchart LR
  Inputs["Pinned flake inputs"] --> Pkgs["nixpkgs plus overlays"]
  Pkgs --> Home["Home Manager module"]
  Home --> Target["Platform-specific home target"]
  Target --> Switch["Activation package or switch"]
```

[flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines the graph, systems, overlay, and outputs. [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix) declares the installed packages, files, activation steps, and launch agents.

## Inputs and overlays

The stable nixpkgs input supplies the base package set. nixpkgs-unstable is imported selectively for packages whose stable versions are too old, including code-cursor, claude-code, codex, chatgpt, macshot, and the Darwin Albert build. Home Manager follows stable nixpkgs; the Claude Desktop Linux flake intentionally keeps its own compatible nixpkgs because its build still uses nodePackages.asar. The Pi overlay and local package overlay extend the package set.

Local packages are called from pkgs/ and exposed through localPackagesOverlay. Binary-native Darwin applications are repacked without rebuilding their upstream payloads. The locked revisions and hashes for these inputs are recorded in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock).

## Home Manager targets

The username is declared once as liangliangdai. The flake derives the home directory and target names from it, so a fork changes the username in one place. The exported configurations are:

| Target | System |
| --- | --- |
| liangliangdai | x86_64-linux |
| liangliangdai-x86_64-linux | x86_64-linux |
| liangliangdai-aarch64-darwin | Apple Silicon macOS |
| liangliangdai-x86_64-darwin | Intel macOS |

Each target passes platform-derived values, optional Claude Desktop and Paperclip packages, and the username/home directory into the shared Home Manager module. The module then uses lib.optionals and pkgs.stdenv checks to select Linux or Darwin applications. Paperclip is omitted automatically on systems where its input has no package.

## Supported Systems

The declared system matrix is x86_64-linux, aarch64-darwin, and x86_64-darwin. Linux receives nixpkgs GUI packages such as CopyQ, Clash Verge Rev, and OBS. Darwin receives local application repacks, Colima, Chrome, and macOS utilities; the ChatGPT desktop app is additionally limited to Apple Silicon. Docker on macOS uses the Colima user LaunchAgent configured in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix).
