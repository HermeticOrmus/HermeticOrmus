# Hermetic Ormus

Sacred technology under the [Gold Hat](https://github.com/HermeticOrmus/gold-hat-manifesto) principle: **empower or extract?** Always empower.

[ormus.solutions](https://ormus.solutions) · [@dbodartm](https://x.com/dbodartm) · [LinkedIn](https://linkedin.com/in/hermeticormus)

---

## Start here

Four plugin packs for Claude Code. Each one is a plugin marketplace: run its two lines inside Claude Code.

### [LibreUIUX-Claude-Code](https://github.com/Ormus-Solutions/LibreUIUX-Claude-Code) ![Stars](https://img.shields.io/github/stars/Ormus-Solutions/LibreUIUX-Claude-Code?style=flat-square&color=aa8142)

Flagship UI/UX system for Claude Code: 72 plugins in one marketplace, with design mastery, archetypal design, accessibility and frontend workflows.

```
/plugin marketplace add Ormus-Solutions/LibreUIUX-Claude-Code
/plugin install design-mastery@libreuiux
```

### [claude-code-game-development](https://github.com/HermeticOrmus/claude-code-game-development) ![Stars](https://img.shields.io/github/stars/HermeticOrmus/claude-code-game-development?style=flat-square&color=aa8142)

Game dev for Claude Code: 88 plugins, 23 of them for games (Godot, Unity, Unreal, shaders, multiplayer, audio), plus a game dev manual.

```
/plugin marketplace add HermeticOrmus/claude-code-game-development
/plugin install godot-development@claude-code-game-development
```

### [LibreEmbed-Claude-Code](https://github.com/Ormus-Solutions/LibreEmbed-Claude-Code) ![Stars](https://img.shields.io/github/stars/Ormus-Solutions/LibreEmbed-Claude-Code?style=flat-square&color=aa8142)

Embedded systems, firmware and IoT: 16 plugins, 15 for embedded domains (RTOS patterns, ARM Cortex-M, bootloaders, communication buses) and an optional safety hooks plugin.

```
/plugin marketplace add Ormus-Solutions/LibreEmbed-Claude-Code
/plugin install rtos-patterns@libre-embed
```

### [design-mastery-claude-code](https://github.com/HermeticOrmus/design-mastery-claude-code) ![Stars](https://img.shields.io/github/stars/HermeticOrmus/design-mastery-claude-code?style=flat-square&color=aa8142)

One plugin that teaches design from Saul Bass, Massimo Vignelli, Dieter Rams and Paula Scher, with commands for brand building and design evaluation.

```
/plugin marketplace add HermeticOrmus/design-mastery-claude-code
/plugin install design-mastery@design-mastery
```

## Libre suite (Claude Code)

Domain plugin packs: [UI/UX](https://github.com/Ormus-Solutions/LibreUIUX-Claude-Code) · [Embed](https://github.com/Ormus-Solutions/LibreEmbed-Claude-Code) · [GEO](https://github.com/Ormus-Solutions/LibreGEO-Claude-Code) · [SecOps](https://github.com/Ormus-Solutions/LibreSecOps-Claude-Code) · [FinTech](https://github.com/Ormus-Solutions/LibreFinTech-Claude-Code) · [DevOps](https://github.com/Ormus-Solutions/LibreDevOps-Claude-Code) · [MLOps](https://github.com/Ormus-Solutions/LibreMLOps-Claude-Code) · [Mobile](https://github.com/Ormus-Solutions/LibreMobileDev-Claude-Code) · [Arch](https://github.com/Ormus-Solutions/LibreArch-Claude-Code) · [Copy](https://github.com/Ormus-Solutions/LibreCopy-Claude-Code) · [SessionFlow](https://github.com/Ormus-Solutions/LibreSessionFlow-Claude-Code) · [WhatsApp](https://github.com/Ormus-Solutions/LibreWhatsApp-Claude-Code) · [GameDev](https://github.com/HermeticOrmus/claude-code-game-development)

Every pack is a Claude Code plugin marketplace. Add it the same way as the four above; the plugin names are in its `.claude-plugin/marketplace.json`.

Using one of these? [Open a feedback issue](https://github.com/Ormus-Solutions/LibreUIUX-Claude-Code/issues/new?template=feedback.yml) on its repo: what worked, what is missing. Every piece of feedback gets an answer.

## Desktop and self-hosted tools

| Tool | Description |
|------|-------------|
| [invoice-forge](https://github.com/HermeticOrmus/invoice-forge) | Invoice editor (JSON-backed, Playwright PDF) |
| [ormus-voice](https://github.com/Ormus-Solutions/ormus-voice) | Voice paste for Linux terminals (PTY inject) |
| [ormus-recorder](https://github.com/Ormus-Solutions/ormus-recorder) | Voice recorder PWA + local Whisper |
| [ormus-explore](https://github.com/Ormus-Solutions/ormus-explore) | Token-cheap AST code search |
| [ormus-links](https://github.com/Ormus-Solutions/ormus-links) | Link intelligence PWA |
| [omalogimouse](https://github.com/Ormus-Solutions/omalogimouse) | Logitech MX Master controls for the Omarchy bar |
| [mercurio](https://github.com/Ormus-Solutions/mercurio) | Android console for driving AI coding agents on your own machines over SSH |
| [hypr-gamepad](https://github.com/HermeticOrmus/hypr-gamepad) | Drive Hyprland with any gamepad |
| [voice-flow](https://github.com/HermeticOrmus/voice-flow) | Voice dictation for Linux Wayland with a local whisper |

## New tools

| Tool | Description |
|------|-------------|
| [claude-kit-audit](https://github.com/Ormus-Solutions/claude-kit-audit) | Shows what each skill, command and agent of a Claude Code set-up adds to every session, and which hooks, plugins and MCP servers are failing, slow or unused |
| [ward](https://github.com/Ormus-Solutions/ward) | Turns incoming security alerts into cases: which signals belong together, who acknowledged, what evidence changed |
| [fix-replay](https://github.com/Ormus-Solutions/fix-replay) | Runs the tests of each fix commit of a Python repo against the commit's parent, where they must fail, and against the fix, where they must pass |
| [claude-loops](https://github.com/Ormus-Solutions/claude-loops) | A small bash library for running Claude Code from cron, with a gate in front of each run and a ledger behind it |
| [leak-gate](https://github.com/Ormus-Solutions/leak-gate) | Alerts when a client name, a codename or an internal hostname from your own list lands in a git commit, and reports the place, never the term |


## Grok Libre suite

Grok Build ports of the Libre domain packs (v0 scaffolds under Liquid Gold / Gold Hat):

[UIUX](https://github.com/Ormus-Solutions/LibreUIUX-Grok-Build) · [SessionFlow](https://github.com/Ormus-Solutions/LibreSessionFlow-Grok-Build) · [GEO](https://github.com/Ormus-Solutions/LibreGEO-Grok-Build) · [DevOps](https://github.com/Ormus-Solutions/LibreDevOps-Grok-Build) · [SecOps](https://github.com/Ormus-Solutions/LibreSecOps-Grok-Build) · [Embed](https://github.com/Ormus-Solutions/LibreEmbed-Grok-Build) · [GameDev](https://github.com/Ormus-Solutions/LibreGameDev-Grok-Build) · [Copy](https://github.com/Ormus-Solutions/LibreCopy-Grok-Build) · [Arch](https://github.com/Ormus-Solutions/LibreArch-Grok-Build) · [MLOps](https://github.com/Ormus-Solutions/LibreMLOps-Grok-Build) · [Mobile](https://github.com/Ormus-Solutions/LibreMobileDev-Grok-Build) · [FinTech](https://github.com/Ormus-Solutions/LibreFinTech-Grok-Build) · [WhatsApp](https://github.com/Ormus-Solutions/LibreWhatsApp-Grok-Build)

Doctrine hub: [grok-build-reality-os](https://github.com/HermeticOrmus/grok-build-reality-os) · Jev: [ormus-jev](https://github.com/Ormus-Solutions/ormus-jev) · Systems: [ormus.solutions/systems](https://ormus.solutions/systems)

## Grok Build lane

[grok-build-reality-os](https://github.com/HermeticOrmus/grok-build-reality-os) · [grok-skills](https://github.com/HermeticOrmus/grok-skills) · [grok-build-skills](https://github.com/HermeticOrmus/grok-build-skills) · [claude-exorcist](https://github.com/HermeticOrmus/claude-exorcist)

## Skills

Skill bundles for Claude Code. One marketplace, [ormus-skills](https://github.com/HermeticOrmus/ormus-skills), lists 39 skills plugins, each in its own repo. Add it once from a terminal, then install any plugin by name:

```
claude plugin marketplace add HermeticOrmus/ormus-skills
claude plugin install tdd@ormus-skills
```

[linux-sysadmin-skills](https://github.com/HermeticOrmus/linux-sysadmin-skills) (security, performance, diagnostics, monitoring, maintenance) · [learning-skills](https://github.com/HermeticOrmus/learning-skills) (roadmaps, explanations, practice drills, cheatsheets, comparisons) install the same way, under their repo names.

Drop-in `CLAUDE.md` packs: [commit-standard](https://github.com/HermeticOrmus/commit-standard-skills) · [python-conventions](https://github.com/HermeticOrmus/python-conventions-skills) · [osint](https://github.com/HermeticOrmus/osint-skills) · [opus-magnum](https://github.com/HermeticOrmus/opus-magnum) · [all skills repos](https://github.com/HermeticOrmus?tab=repositories&q=-skills)

---

> Technology that empowers, never extracts. Adopt Gold Hat freely: [gold-hat-manifesto](https://github.com/HermeticOrmus/gold-hat-manifesto).
