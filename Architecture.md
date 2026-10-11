The repository is a flake-based Home Manager configuration. The flake fixes the main nixpkgs and Home Manager release lines, imports a separate unstable nixpkgs for selected newer packages, and composes those inputs with the Pi and llm-agents package sources.

The architecture routes each supported system through a shared package set and then creates a Home Manager configuration whose attribute name is derived from the single username value in flake.nix.

~~~mermaid
flowchart LR
  Inputs["Flake inputs"] --> Outputs["Flake outputs"]
  Local["Local package overlay"] --> Packages["System package set"]
  Outputs --> Packages
  Packages --> Home["Home Manager configuration"]
  Home --> Linux["x86_64 Linux"]
  Home --> Darwin["aarch64 and x86_64 Darwin"]
~~~

## Inputs and overlays

- nixpkgs tracks the nixos-26.05 release and supplies the default package set.
- nixpkgs-unstable is used selectively for packages whose stable versions are too old, including Cursor, Codex, Claude Code, ChatGPT, macshot, and the Darwin Albert build.
- home-manager tracks release-26.05 and follows the stable nixpkgs input.
- pi.nix contributes the Pi overlay and its package.
- llm-agents.nix supplies prebuilt agent packages. The flake selects apm, ccstatusline, claude-desktop, grok-bot, orca, and paperclip only when each attribute exists for the current system.
- The local overlay builds packages under pkgs/ and exposes selected unstable packages through the same package set. Home Manager filters the final package list with lib.meta.availableOn, so unsupported platform packages are omitted.

The exact input revisions are locked in [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock), while the composition and outputs are defined in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix).

## Supported Systems

| Target | Configuration | Platform behavior |
|---|---|---|
| x86_64-linux | liangliangdai-x86_64-linux and the default liangliangdai | Uses the Linux package set and Linux-compatible entries from the shared package list. |
| aarch64-darwin | liangliangdai-aarch64-darwin | Enables macOS applications, launchd agents, Colima, and Apple Silicon Darwin packages. |
| x86_64-darwin | liangliangdai-x86_64-darwin | Enables the Intel-compatible macOS package and application set where package metadata provides support. |

The Home Manager module receives username, homeDirectory, and the system-filtered llm-agents list as extra arguments. It defines the shared environment in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix), including packages, activation steps, shell configuration, session variables, and platform-conditional launchd and application handling.
