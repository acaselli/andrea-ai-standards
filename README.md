# Andrea AI Standards

This repository is the portable, canonical source for my personal AI-agent standards, reusable skills, and development conventions. It is intended for use across Codex, Claude Code, Cursor, Conductor, and other agents that support compatible instruction and Skill formats.

These standards are intentionally opinionated. They encode recurring preferences that generic model knowledge does not capture, while allowing explicit project-specific instructions to override personal defaults.

## Architecture

`AGENTS.md` is a small, always-on bootstrap layer. Detailed guidance lives in reusable Agent Skills, with domain references loaded only when a task needs them:

```text
global agent instructions
        ↓
small AGENTS.md
        ↓
relevant Skill
        ↓
only the relevant reference file(s)
```

This progressive-loading model keeps unrelated standards out of an agent's context. Related concerns belong in a coherent domain Skill rather than a collection of overlapping micro-Skills.

## Structure

```text
andrea-ai-standards/
├── README.md
├── LICENSE
├── AGENTS.md
├── CLAUDE.md
├── install.sh
├── sync.sh
├── VERSION
├── CHANGELOG.md
└── skills/
    ├── andrea-code-review-council/
    │   └── SKILL.md
    └── andrea-ui-design/
        ├── SKILL.md
        └── references/
            ├── data-tables.md
            └── errors-and-feedback.md
```

Every personal Skill uses the `andrea-` prefix as part of its actual Skill name. The first is `andrea-ui-design`, which contains the shared UI control plane (component stack, library selection, web app defaults) and routes table work and error or feedback work to their detailed reference standards. `andrea-code-review-council` runs rounds of independent review by Claude Fable and GPT Astra and brings disagreements and functionality changes to me.

The repository will grow from real usage and repeated preferences, not by accumulating generic best practices or speculative placeholder guidance.

## Install on a new machine

Clone the repository somewhere permanent, then run the installer:

```sh
git clone https://github.com/acaselli/andrea-ai-standards.git ~/Code_Repos/andrea-ai-standards
~/Code_Repos/andrea-ai-standards/install.sh
```

The script is idempotent. It symlinks every `skills/andrea-*` Skill into `~/.claude/skills` and `~/.codex/skills`, links `~/.codex/AGENTS.md` to `AGENTS.md`, adds an `@` import of `AGENTS.md` to `~/.claude/CLAUDE.md` (creating the file if needed), and adds the `SessionStart` auto-sync hook to `~/.claude/settings.json` and `~/.codex/hooks.json`. Re-run it after adding a new Skill. It refuses to run from a linked worktree so a throwaway workspace is never wired in by mistake.

Codex asks you to trust changed hooks on its next launch; run `codex` once and accept.

## Versioning and updates

The current version lives in `VERSION` and changes are recorded in `CHANGELOG.md`, following Semantic Versioning: patch for wording fixes, minor for new or expanded guidance, major for changes that reverse or remove earlier guidance. Every change that alters guidance bumps the version and adds a changelog entry in the same commit.

Keeping the local clone current is the harness's job, not the model's. A `SessionStart` hook in `~/.claude/settings.json` and `~/.codex/hooks.json` runs `sync.sh`, which fast-forwards the clone to `origin/main` at the start of every session and stays silent when offline or sandboxed. If the clone is on another branch or has local changes or commits that block the update, both tools show a warning with the command to fix it. Updated standards apply from the next session.
