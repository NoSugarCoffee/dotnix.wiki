The package list lives in [home/home.nix](https://github.com/NoSugarCoffee/dotnix/blob/main/home/home.nix). It combines common packages with `llmAgentsPackages`, filters platform-dependent packages using `meta.availableOn`, and adds Chrome and Colima only on Darwin.

## Package categories

- **AI and agents:** Codex, Claude Code, pi-coding-agent, agent-access, Bitwarden CLI, and packages from llm-agents such as Claude Desktop, APM, ccstatusline, Orca, and Paperclip where supported.
- **Terminal and development:** zsh completions, kitty, zellij, zoxide, yazi, Git, GitHub/GitLab CLIs, Docker client and Compose, just, Python with pip/ipython, pnpm, asdf, IntelliJ IDEA, and Cursor.
- **Desktop and media:** browser, editor, screen recording, launcher, clipboard, and network applications selected by host platform.
- **Overlay tools:** unstable `macshot`, `code-cursor`, Claude Code, Codex, ChatGPT, and local Darwin repacks are exposed through the flake overlay.

Platform-specific packages are not silently emulated: availability metadata decides whether a package enters the profile. Darwin launch agents and activation scripts add runtime behavior described in [[Operations]].

The configuration also installs asdf-managed Go, Node.js, Java, and Maven versions during activation. Python is supplied by nixpkgs because the asdf Python plugin compiles from source.
