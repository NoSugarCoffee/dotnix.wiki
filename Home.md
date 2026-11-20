## Overview

dotnix is a reproducible Home Manager flake for personal Linux and macOS environments. It declares packages, shell configuration, application settings, launch agents, and platform-specific activation in one version-controlled configuration. The supported targets are `x86_64-linux`, `aarch64-darwin`, and `x86_64-darwin`.

The configuration installs terminal, development, desktop, networking, and AI-agent tools. Packages are selected by platform and sourced from nixpkgs plus the `llm-agents` and `nur-packages` flake inputs.

See [[Getting Started]] for installation and [[Operations]] for routine commands.

## Quick Reference

The usual day-to-day command is:

```sh
just switch
```

Useful alternatives:

```sh
just build        # Build without activating
just generations  # Show Home Manager generations
just update       # Update flake inputs
just test         # Run the Python test suite
just show         # Show flake outputs
```

The command definitions are in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile). The complete managed-package inventory is maintained in [README.md](https://github.com/NoSugarCoffee/dotnix/blob/main/README.md).
