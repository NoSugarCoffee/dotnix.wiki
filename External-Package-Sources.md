## Package sources outside nixpkgs

The flake keeps packages missing from stable nixpkgs in two inputs. Both inputs retain their own nixpkgs pins because cache hits depend on matching the upstream build graph.

| Source | Contents | Platform and cache |
|---|---|---|
| [`llm-agents.nix`](https://github.com/numtide/llm-agents.nix) | `apm`, `ccstatusline`, `claude-code`, `claude-desktop`, `grok-bot`, `orca`, `paperclip` | Ships prebuilt packages for supported systems; cached at `cache.numtide.com`. Intel macOS has no package set and names are skipped. |
| [`NoSugarCoffee/nur-packages`](https://github.com/NoSugarCoffee/nur-packages) | macOS repacks and other packages nixpkgs lacks | Prebuilt for supported systems; cached at `nosugarcoffee.cachix.org`. Intel macOS uses its overlay against this flake’s 26.05 packages. |

`llmAgentsPackages` in [`flake.nix`](https://github.com/NoSugarCoffee/dotnix/blob/main/flake.nix) filters the AI names by the selected system. Other modules consume optional packages through `pkgs.nosugarcoffee`, so unsupported attributes do not break evaluation.

Update both sources with:

```sh
nix flake update
```

No package derivation is added to this repository for these cases; package changes belong in the external NUR repository.
