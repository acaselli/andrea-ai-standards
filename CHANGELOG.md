# Changelog

Notable changes to these standards. Versions follow [Semantic Versioning](https://semver.org/): patch for wording fixes, minor for new or expanded guidance, major for changes that reverse or remove earlier guidance.

## [2.0.0] - 16 December 2026

### Changed

- `andrea-code-review-council` Skill: GPT Astra 6.3 replaces GPT Sol 6.1 as the OpenAI reviewer. On two past changes from Andrea's apps, each with bugs that a later review had found, both models caught all four known bugs, but Astra also found 13 other real problems where Sol found 2, in about the same time. It costs roughly five times as much per review. Codex offers no fast mode for Astra, so it runs at standard speed. In T3 Code it still runs as its own thread, with the before-and-after fingerprint catching any edit: OpenAI rates its risk of unrequested actions about the same as Sol 6.1's.

## [1.0.0] - 13 November 2026

### Changed

- `andrea-code-review-council` Skill: Claude Fable 5.2 replaces Claude Opus 5.5 as the Claude reviewer. It is stronger at finding subtle problems, and it is a different model from the Opus sessions that usually write the code, so it is less likely to share their blind spots. A third reviewer was considered and dropped: two Claude models tend to raise the same findings, at twice the cost. Each reviewer now has 20 minutes per round instead of 15, because Fable can take longer on large changes.

## [0.8.0] - 12 November 2026

### Added

- `andrea-code-review-council` Skill: in T3 Code, Sol now runs as a delegated Codex thread (`delegate_task`), so Andrea sees it next to Opus instead of as a hidden background command. It reviews the shared checkout so uncommitted changes are included. T3 Code has no read-only mode for it, so the before-and-after fingerprint is what catches an edit, and the round's 15-minute deadline now covers Sol too. Elsewhere, including Conductor, Sol still runs through `codex exec` as before.

## [0.7.0] - 04 November 2026

### Added

- `andrea-code-review-council` Skill: on request, two fresh read-only reviewers (Claude Opus 5.5 as a subagent, GPT Sol 6.1 in fast mode through `codex exec`, both at high effort) review the work in parallel each round. They are told to hold their ground, check the previous round's fixes, and label findings by severity and kind. Every disagreement over a blocking or should-fix finding and every functionality change go to Andrea in the same round, with a real example and the effect on the user. A round that led to fixes for blocking or should-fix findings, including fixes that follow Andrea's decisions, is followed by another; after five rounds, or sooner if the same problems keep coming back, Andrea decides, round by round, whether to continue; scores go into the pull request. Re-run `install.sh` to link the new Skill.

## [0.6.1] - 21 October 2026

### Fixed

- Auto-sync: the `SessionStart` hook now runs `sync.sh`, which always follows `main` and warns in Claude Code and Codex when the clone is on another branch or cannot fast-forward, instead of silently updating the wrong branch or nothing. Re-run `install.sh` to replace the old hook.

## [0.6.0] - 17 October 2026

### Added

- `AGENTS.md`: "Versioning and changelog" — keep the version in one file that everything else reads; where it must be repeated, a CI check enforces that the copies match, and a bump updates every copy and runs that check before pushing.

## [0.5.0] - 06 October 2026

### Added

- `AGENTS.md`: "Dependency updates" section — Dependabot alerts and security updates always on; version updates monthly, grouped per ecosystem, with a 7-day cooldown and runtime majors ignored; Docker image updates kept because images get no alerts; a 7-day minimum release age in the package manager, waived per package for vulnerabilities that reach the running app; alerts judged by exposure, not severity; Dependabot pull requests merged without their own version bump, listed in the next release.
- `AGENTS.md`: "External services via MCP" section — confirm before any MCP call that creates, updates, deploys, or publishes, one confirmation per call, and no CLI or raw-API workaround after a refusal (merged in #7 without its own entry).

## [0.4.0] - 04 September 2026

### Added

- `AGENTS.md`: "Writing code" section (type safety and no `any`, comment what the code can't show, keep comments current) and "Tests" section (few focused tests, behavior over implementation, no un-failable tests, never weaken a test to go green, failing test first when fixing bugs).
- `AGENTS.md`: "Pull requests" section — human-readable titles following the repository's conventions, problem-first descriptions with a bad/good example, and a footer naming the model and harness.
- `AGENTS.md`: initiative rules in "How to work" — implement or propose small things I likely missed, propose bold ideas without building them unasked, a named list of explicit-request-only destructive actions, and questions are read-only.
- `AGENTS.md`: delegation rule — match ceremony to the task and assign file ownership when agents run in parallel.
- `CLAUDE.md`: repo-maintenance instructions for agents working in this repository (version and changelog bump on every guidance change, Skill descriptions as trigger conditions), kept out of the global `AGENTS.md`.

### Changed

- `AGENTS.md`: servers must be launched fully detached (`setsid` on Linux, `nohup … & disown` on macOS), never as a harness-tracked background task that keeps the turn running in Conductor; report the log file and the exact stop command, and stop wrapper processes like `pnpm dev` as a group or by a workspace-specific command-line match.
- `andrea-ui-design`: Skill description now includes the everyday trigger words page, screen, layout, and styling.

## [0.3.0] - 02 September 2026

### Added

- `AGENTS.md`: error rule splitting plain, actionable user-facing messages from technical detail in the logs.
- `references/errors-and-feedback.md`: error wording standard (first-time-reader test, state whether the action happened, keep user input, no app persona), error classes with placement, what never to reveal, good and bad examples, toast usage rules moved here from the data-tables reference, and toast durations (errors and action-required warnings persist until dismissed, success and info time out, repeated failures update in place).
- `andrea-ui-design`: Sonner named as the toast default in the component stack (a stated exception to shadcn-first, since the Base UI distribution now ships its own Toast), and a "Choosing visual libraries" section with ordered selection criteria (shadcn adoption, visual polish, maintenance, reliability, customizable yet composable) for anything shadcn does not cover.

### Changed

- Changelog entry dates now follow the repository's own `DD MMMM YYYY` rule.
- `README.md`: structure and Skill description updated for the second reference.

## [0.2.0] - 02 September 2026

### Added

- `AGENTS.md`: human-readable date convention (`DD MMMM YYYY` in human-facing content, ISO 8601 for machine-readable data) and versioning/changelog requirements for every web app, migrated from the pre-repo global instructions.
- `andrea-ui-design`: component stack standard (shadcn/ui on Base UI, catalog check before hand-rolling, no default browser controls) and web app defaults (collapsible sidebar shell, light and dark mode, Italian and English i18n from the start).
- `references/data-tables.md`: concrete pagination defaults (50 rows per page, 25/50/100/All selector, visible total row count).

## [0.1.1] - 02 September 2026

### Added

- `install.sh`: idempotent setup of skills, instruction files, and the auto-sync hook on a new machine.

## [0.1.0] - 01 September 2026

### Added

- `AGENTS.md` bootstrap layer with progressive Skill loading, a simplicity-first default, and a rule keeping code-writing subagents on the session's model.
- `AGENTS.md` section on local servers in parallel workspaces: reuse running databases, prefer Conductor run scripts, and leave no polling tasks in the background.
- `andrea-ui-design` Skill: core UI workflow and reference routing.
- `references/data-tables.md` data-table standard.
- `VERSION` file and this changelog.
