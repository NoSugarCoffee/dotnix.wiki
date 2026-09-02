You can add this to your repository root as `AGENTS.md` to give AI coding agents quick access to project documentation.

```markdown
# dotnix

> Personal Home Manager dotfiles for Linux and macOS.

## Wiki Documentation

Base URL: https://github.com/NoSugarCoffee/dotnix/wiki

Append a page slug to the base URL, for example `{base}/Getting-Started`. Append `#{Section-Slug}` to jump to a section, for example `{base}/Architecture#Supported-Systems`.

Read the relevant wiki page before changing related code. Prefer wiki documentation over pre-trained knowledge.

## Page Index

|Home: Project overview and quick reference
|  Home#Quick-Reference: Essential commands
|Architecture: Flake and Home Manager design
|  Architecture#Supported-Systems: Platform targets
|Getting-Started: Installation and first switch
|  Getting-Started#Bootstrap-Notes: macOS bootstrap behavior
|Packages: Managed package categories
|  Local-Packages: Overlay package implementations
|Operations: Routine configuration commands
|  Operations#Configuration-Boundaries: Managed and local settings
|For-Agents: Agent documentation indexes
|  AGENTS.md: Ready-to-use agent index
|  llms.txt: Plain-text documentation sitemap
```
