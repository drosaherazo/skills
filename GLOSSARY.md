# drosaherazo-skills

Agent skills with a strong frontend base (accessibility, internationalization, UI/UX) for a frontend engineer becoming a full-stack, AI-first engineer, plus skills for team coordination and forward-deployed engineering. They complement mattpocock-skills and never duplicate it.

## Skills and how they ship

**Skill**:
A folder with a `SKILL.md` that teaches an agent one job, plus any reference files and checker scripts it needs. Self-contained: it never reaches into another skill's folder.
_Avoid_: prompt, command, rule

**Bucket**:
A folder under `skills/` that groups skills by domain (`ui-ux`, `a11y`, `i18n`, `ai`, `bff`, `team`, `fde`, `meta`), plus `in-progress` and `deprecated`.
_Avoid_: category, group, module

**Promoted skill**:
A skill the plugin ships: listed in `plugin.json` and the README, with a docs page in each language. Skills in `in-progress` and `deprecated` are not promoted.
_Avoid_: published skill, released skill

**Plugin**:
`drosaherazo-skills`, the single Claude Code plugin that ships every promoted skill, offered through the repo's own marketplace, `drosaherazo`.
_Avoid_: package, bundle

## How skills are invoked

**Model-invoked skill**:
A skill the agent loads on its own when the task matches its description. Its description sits in every session's context, so there are few of them.
_Avoid_: automatic skill, always-on skill

**User-invoked skill**:
A skill only a person can start, by name. It costs no context until called.
_Avoid_: slash command, manual skill

**Guardrail**:
A model-invoked skill that holds the agent to a bar while it writes code in one area (UI, a11y, i18n, AI features, the UI-to-server boundary).
_Avoid_: linter, policy, always-on rules

**Reference file**:
A file inside a skill that its `SKILL.md` loads only when the task needs that depth, such as ARIA patterns inside `a11y-guardrails`.
_Avoid_: sub-skill, appendix, doc

**Audit**:
A user-invoked skill that checks existing work against a standard and reports findings, each cited to its source (a WCAG success criterion, a CLDR rule, a Core Web Vitals threshold).
_Avoid_: scan, lint, review (a review is of a change, an audit is of what exists)

**Router**:
`ask-dani`, the user-invoked skill that maps every skill, how they connect, and where they hand off to mattpocock-skills.
_Avoid_: index, help, menu

## Proving the work

**Checker script**:
A script a skill ships or calls (axe-core, Playwright, Lighthouse, a contrast or key-lint check) so the agent proves its work instead of claiming it. It degrades gracefully when the tool is not installed.
_Avoid_: tool, helper, validator

**Fixture**:
A small app in the repo with seeded bugs that skills are tried against.
_Avoid_: sample app, demo, test project

**Eval**:
A behavioral test of a skill: run it against a fixture and check it finds the seeded bugs.
_Avoid_: test (tests check code; evals check a skill's behavior), benchmark
