## Daily commands

The [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile) derives `USER`, the host system, and the Home Manager configuration name. The normal workflow is:

```sh
just switch       # evaluate and activate the current target
just build        # build activationPackage without changing the profile
just generations  # list generations
just show         # inspect apps, packages, and configurations
just update       # rewrite flake.lock from upstream inputs
```

The equivalent first switch uses `nix run .#home-manager -- switch --flake .#<target>`. `nix flake update` changes the lock file; review the resulting package graph before applying it.

## Activation behavior

Home Manager creates package and configuration links, then runs additional activation steps. Codex and Claude settings are copied or merged as writable files: declared keys are synchronized while trust decisions, plugins, and other machine-owned keys remain editable.

On Darwin, launchd starts Albert, Scroll Reverser, and Colima at login. Colima receives the configured proxy and starts with the Docker client path. Nix garbage collection removes generations older than 14 days.

asdf activation installs Go `1.27.1`, Node `26.7.0`, Maven `3.9.16`, Java `temurin-jre-26.0.2+10`, and an additional Temurin 21 LTS JDK. Failures are warnings so a slow network or missing macOS build tool does not abort the switch. The Lark CLI is installed into the same managed Node tree when possible.

Pi extensions are installed imperatively after link generation. Desired extensions are `pi-computer-use`, `pi-agent-browser-native`, `pi-a2a-adaptor`, `pi-provider-kiro`, and `pi-auto-name`; obsolete sources are removed only after all desired extensions are present. The auto-name extension is patched to ignore Zellij plugin panes.

## Configuration Boundaries

Declarative state includes packages, zsh, terminal files, proxy variables, launchd agents, activation behavior, and selected Codex and Claude settings. Git identity remains machine-local because it depends on checkout-specific `includeIf` paths. The writable Codex and Claude files preserve settings not declared by this repository. asdf-managed runtimes and Pi extensions are installed during activation but remain mutable user state. Docker is a client package on Linux and uses a Colima VM on macOS.
