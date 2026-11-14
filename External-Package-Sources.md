## Package Sources

Most packages come from the stable nixpkgs input. Packages absent from that release are supplied through overlays rather than local derivations.

| Source | Used for | Platform behavior | Cache |
| --- | --- | --- | --- |
| `llm-agents` | AI-agent packages such as Claude Code, Claude Desktop, `apm`, `ccstatusline`, Grok Bot, Orca, and Paperclip | Packages are selected only when the input ships them; Intel macOS is skipped | `cache.numtide.com` |
| `nur-packages` | NoSugarCoffee’s packages, including applications not in nixpkgs or packages that are Linux-only upstream | Uses the published package set where available; Intel macOS applies the overlay against stable nixpkgs | `nosugarcoffee.cachix.org` |
| `nixpkgs-unstable` | Selected newer packages such as `macshot`, `code-cursor`, and `codex` | Not evaluated for Intel macOS; stable fallbacks or omission apply there | `cache.nixos.org` and configured mirrors |

### AI-agent packages

[`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) defines `llmAgentsPackages` by filtering the requested names against `llm-agents.packages.<system>`. This keeps platform gaps explicit and avoids vendoring replacements. The input intentionally does not follow dotnix’s nixpkgs pin: its binaries are built against its own pin, which is required for cache hits.

### NoSugarCoffee packages

The `nur-packages` overlay is exposed as `pkgs.nosugarcoffee`. Modules use optional lookups so a package is included only on systems that support it. Like `llm-agents`, this input keeps its own nixpkgs pin because the published binaries and hashes depend on it.

The configured substituters in [`apps/nix/default.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) include the Numtide and NoSugarCoffee caches, along with the pi and nix-community caches used by other flake inputs. The daemon must trust the user for user-level substituters to take effect.
