# Ship one plugin shaped like mattpocock-skills, complementing it

The repo started as portable Claude Code dotfiles (ADRs 0001 to 0004, removed with that code; git history keeps them) and became a skills repo. It follows the shape of mattpocock/skills: one plugin, `drosaherazo-skills`, with skills in bucket folders, a docs page per promoted skill, a router skill, changesets, and a curated contribution bar. It assumes mattpocock-skills is installed and complements it: these skills cover frontend, AI, backend-for-frontend, team and forward-deployed work, and hand off to his skills by name (audit findings go to `/to-tickets`; `frontend-review` defers general correctness to `/code-review`) instead of rewriting them.

Skills are plain `SKILL.md` folders and each is self-contained, so the same files install through the Claude Code plugin, skills.sh, or a symlink into `~/.claude/skills` or `~/.agents/skills`.

## Considered Options

- **Keep the dotfiles code beside the skills:** two unrelated products in one repo, with every change dragging the other along.
- **One plugin per domain:** lets people install only what they need, but differs from the shape this repo copies and multiplies manifests and releases.
- **Standalone, with its own spec, TDD and review skills:** duplicates mattpocock-skills, which is already installed.
