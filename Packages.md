The package set is declared in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). Most command-line tools are shared across platforms; conditional lists add desktop applications and services for Linux or macOS.

## Shared packages

AI and development tools include Codex, Claude Code, the Claude session registry, ccstatusline, Pi, APM, agent-access, Bitwarden CLI, asdf, Python with pip and IPython, Git, GitHub/GitLab CLIs, IntelliJ IDEA, and Cursor. Shared utilities include Kitty, Zellij, zoxide, Yazi, Nix Zsh completions, translation support, Just, Docker client/Compose, and pnpm.

## Platform-specific packages

| Platform | Packages and behavior |
| --- | --- |
| Linux | CopyQ, Clash Verge Rev, and OBS Studio from nixpkgs; the Linux Claude Desktop flake package when available. |
| macOS | Chrome, Clash Verge Rev, Maccy, Claude Desktop, MacShot, Pulsar, Albert, Scroll Reverser, Ping Island, OBS Studio, JetBrains Air, Ego Lite, PI-Desktop, and Colima. |

On macOS, Colima supplies the Docker VM while only the Docker client and Compose are installed. Launchd starts Colima at login. Home Manager also installs the Compose CLI plugin under `~/.docker/cli-plugins`.

## Local package boundary

Packages unavailable or unsuitable in nixpkgs are built through the overlay in [flake.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix). The local set mixes source adaptations with repacks of official binary DMGs or archives. Detailed provenance and caveats are listed in [[Local Packages]].
