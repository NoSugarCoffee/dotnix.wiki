## Package Resolution

`flake.nix` keeps external package sources separate from the stable Home Manager package set. The `llm-agents` input supplies prebuilt AI tools and is queried per system; `lib.attrVals` selects only names present for that target. This avoids creating local derivations for platforms the upstream input does not support.

The `nur-packages` input is exposed through the `nosugarcoffee` overlay namespace. On systems with published packages it uses the input's package set. On Intel macOS, where upstream unstable no longer provides the same path, the overlay filters the NUR overlay against the selected platform and builds locally against nixpkgs 26.05.

| Input | Examples | Cache |
|---|---|---|
| `llm-agents` | APM, Claude Code, Claude Desktop, Orca, Paperclip | `cache.numtide.com` |
| `nur-packages` | OBS, Clash Verge, Cida, Ego Lite, app repacks | `nosugarcoffee.cachix.org` |

Both inputs keep their own nixpkgs revisions rather than following this repository's stable pin, because cache artifacts depend on those revisions.

Source: [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix)
