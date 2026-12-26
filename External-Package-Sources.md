Packages absent from the selected nixpkgs revision are supplied by two flake inputs rather than local derivations.

| Source | Role | Platform behavior | Cache |
| --- | --- | --- | --- |
| `llm-agents` | AI-agent packages such as Antigravity CLI, Claude Code, Codex, Pi, Orca, and related tools. | Names are selected only when the input publishes them for the target system; Intel macOS has no input package set. | `cache.numtide.com` and `pi.cachix.org` |
| `nur-packages` | Other missing or Linux-only packages, including desktop repacks. | Uses its published package set where available; on `x86_64-darwin`, its overlay builds compatible packages against the repository's nixpkgs pin. | `nosugarcoffee.cachix.org` |

## Overlay and selection

`flake.nix` exposes the NUR set as `pkgs.nosugarcoffee` and adds selected unstable packages where the stable branch is too old. Modules guard optional packages with platform availability checks. AI names are collected in `llmAgentsPackages`; the Pi module receives a separate package when the target publishes it.

The inputs intentionally keep their own nixpkgs pins so their binary caches match. The [Nix module](https://github.com/NoSugarCoffee/dotnix/blob/main/apps/nix/default.nix) lists the trusted substituters, including the agent, Pi, community, and NoSugarCoffee caches. The daemon must trust the user for user-level substituters to take effect; macOS bootstrap configures that prerequisite.

## Updates

The daily flake-update workflow moves pinned revisions after CI succeeds. To update locally, run `just update`, then build the target configuration and run the test and lint recipes.
