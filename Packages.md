The common package set is declared in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). It includes coding-agent tools, Git and hosting CLIs, `just`, zsh completions, Python with pip and IPython, JetBrains IDEA, Cursor, asdf, and translation/session utilities.

| Category | Examples | Platform |
| --- | --- | --- |
| Agent tooling | codex, claude-code, pi-coding-agent, apm, agent-access, bitwarden-cli | Common |
| Development | git, gh, glab, asdf, Python, IDEA, Cursor | Common |
| Terminal | kitty, zellij, zoxide, just, completions | Common/configured |
| Linux desktop | copyq, clash-verge-rev, obs-studio, Claude Desktop | Linux |
| macOS desktop | Chrome, Maccy, Claude Desktop, Pulsar, Albert, OBS, Air | macOS |

## Local Packages

The overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) makes local derivations available by name. Platform-specific packages are selected in the Home Manager module; common local tools are available across Unix targets. See [[Local Packages]] for the complete inventory and packaging caveats.

The `pi-coding-agent` package is a prebuilt npm release of the minimal coding-agent harness. It is now included in the common Home Manager package list and exposes the `pi` executable.
