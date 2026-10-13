## Package model

Each directory under [apps/](https://github.com/NoSugarCoffee/dotnix/tree/main/apps) is a Home Manager module. Most modules add a nixpkgs package or configure a program; platform-limited modules filter packages against the host platform. The README’s managed-package table is the user-facing inventory.

Package sources fall into three groups:

- **Cross-platform nixpkgs packages:** shell, developer, terminal, AI, and utility tools such as Git, Docker client, Zellij, Python, and Home Manager.
- **Platform-specific nixpkgs or unstable packages:** macOS applications such as ChatGPT, Chrome, Colima, Maccy, and MacShot; the overlay imports unstable for packages that lag in stable nixpkgs.
- **Prebuilt agent packages:** `apm`, `ccstatusline`, `claude-desktop`, `grok-bot`, `orca`, and `paperclip` come from `llm-agents.nix` when that system publishes them.

The overlay also exposes local derivations. Their source versions, URLs, architecture mappings, and hashes live beside each package in `pin.json`.
