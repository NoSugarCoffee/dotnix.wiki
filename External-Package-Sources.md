Two flake inputs provide packages that stable nixpkgs does not carry:

| Input | Packages | Platform behavior |
|---|---|---|
| [llm-agents.nix](https://github.com/numtide/llm-agents.nix) | APM, ccstatusline, Claude Code, Claude Desktop, Grok Bot, Orca, Paperclip | Uses its own nixpkgs-unstable pin and cache; no Intel macOS builds |
| [NoSugarCoffee/nur-packages](https://github.com/NoSugarCoffee/nur-packages) | macOS repacks and other non-AI packages | Uses <code>nosugarcoffee.cachix.org</code>; Intel Mac builds through the overlay against nixpkgs 26.05 |

The [flake](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) exposes the first input through <code>llmAgentsPackages</code>, filtering package names against the selected system. The second appears under <code>pkgs.nosugarcoffee</code>, with an overlay fallback for systems not served by its binary package set.

The package lists are intentionally kept outside this repository. Update [flake.lock](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.lock) to consume newer revisions; do not add local <code>package.nix</code> derivations here.
