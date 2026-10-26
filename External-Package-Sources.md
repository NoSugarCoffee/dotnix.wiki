The flake uses separate package sources because no single nixpkgs revision provides every managed tool or every platform build.

| Source | Role | Systems and cache |
|---|---|---|
| nixpkgs 26.05 | Base packages and Home Manager's package set | All supported systems; standard Nix substituters |
| nixpkgs-unstable | Selected newer packages such as MacShot, Cursor, Codex, and ChatGPT | Selected systems through the overlay |
| llm-agents.nix | APM, ccstatusline, Claude Code, Claude Desktop, Grok Bot, Orca, and Paperclip | Linux and Apple Silicon macOS where published; `cache.numtide.com` |
| NoSugarCoffee/nur-packages | Missing or Linux-only packages, especially macOS application repacks | Published systems use `nosugarcoffee.cachix.org`; Intel macOS builds locally against 26.05 |
| pi.nix | Pi coding agent and its dependencies | Through the Pi overlay and `pi.cachix.org` |

The `llm-agents` input keeps its own nixpkgs pin so its cache remains usable. The NoSugarCoffee overlay similarly keeps its own pin. The selected package set filters packages by system availability instead of defining local replacements.

On macOS, bootstrap adds the NoSugarCoffee cache at the daemon level before the first switch. The Home Manager Nix module manages the per-user substituter order, including regional mirrors, Pi, nix-community, Numtide, NoSugarCoffee, and cache.nixos.org.
