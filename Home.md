dotnix is a reproducible Home Manager flake for a personal Linux and macOS environment. It declares packages, dotfiles, and tool configuration in version-controlled Nix.

## Overview

The flake targets x86_64 Linux, Apple Silicon macOS, and Intel macOS. It pins nixpkgs and Home Manager to the 26.05 release lines, while selectively using nixpkgs-unstable and prebuilt inputs for newer tools. The username is defined once in flake.nix and drives Home Manager target names, home paths, CI, and bootstrap.

Use [[Getting Started]] for installation and first activation. [[Operations]] covers routine switches, builds, generation inspection, and input updates.

## Capabilities

The managed environment includes AI-agent tools, terminal utilities, editors, development clients, browsers, screen recording, networking, and platform-specific desktop applications. Home Manager also maintains shell setup, proxy variables, macOS launch agents, Nix garbage collection, Codex and Claude settings, and Pi extensions.

Package availability is filtered by the selected platform. Darwin-only applications are not attempted on Linux, while grok-bot and other packages missing from a system are skipped when assembling the llm-agents package set.

## Quick Reference

| Task | Command |
|---|---|
| Apply the current target | just switch |
| Build without activating | just build |
| List generations | just generations |
| Inspect outputs | just show |
| Update inputs | just update |

The commands are defined in [justfile](https://github.com/NoSugarCoffee/dotnix/blob/main/justfile).
