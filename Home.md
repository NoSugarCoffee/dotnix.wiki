dotnix is a declarative Home Manager flake for reproducible Linux and macOS environments. It manages packages, dotfiles, launch services, and tool settings from one version-controlled configuration.

## Supported platforms

The flake exposes Home Manager configurations for x86_64 Linux, Apple Silicon macOS, and Intel macOS. AI-agent packages that are unavailable on Intel macOS are skipped automatically.

## Quick links

- [[Getting Started]] covers first installation and switching.
- [[Packages]] summarizes the managed tools and external package sources.
- [[Operations]] documents routine commands and machine-local boundaries.

#### Quick Reference

Apply the current platform configuration:

```sh
just switch
```

Build without activating it, inspect outputs, or list generations:

```sh
just build
just show
just generations
```

Update pinned inputs and run the test suite:

```sh
just update
just test
```

The flake keeps the account name in one place, `flake.nix`, while macOS bootstrap rewrites it in a temporary source copy for the current user.
