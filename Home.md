## Overview

dotnix is a reproducible Home Manager configuration for personal Linux and macOS environments. It declares packages, application bundles, shell configuration, agent settings, launch agents, and maintenance tasks in one flake. Supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

The [Getting Started](https://github.com/NoSugarCoffee/dotnix/wiki/Getting-Started) guide covers first installation; [Operations](https://github.com/NoSugarCoffee/dotnix/wiki/Operations) covers routine switches, builds, updates, and local configuration boundaries.

## Quick Reference

- New macOS machine: `curl -fsSL https://raw.githubusercontent.com/NoSugarCoffee/dotnix/main/scripts/bootstrap-macos.sh | bash`
- Apply the current configuration: `just switch`
- Build without switching: `just build`
- Inspect generations: `just generations`
- Run tests: `just test`
- Update flake inputs: `just update`

See the [README](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md), [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile), and [bootstrap script](https://github.com/NoSugarCoffee/dotnix/blob/main/scripts/bootstrap-macos.sh) for the canonical commands.
