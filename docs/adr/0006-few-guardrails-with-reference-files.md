# Keep model-invoked skills to a few guardrails that load reference files

Every model-invoked skill puts its description in every session's context, and many similar descriptions compete to trigger. So only five skills are model-invoked, one guardrail per area (`ui-guardrails`, `a11y-guardrails`, `i18n-guardrails`, `ai-guardrails`, `bff-guardrails`). Depth such as ARIA patterns, design tokens, ICU messages or web performance lives in reference files inside a guardrail, which it loads only when the task needs them. Every other skill (audits, reviews, setup, team and forward-deployed writing) is user-invoked and costs no context until a person calls it.

## Considered Options

- **One model-invoked skill per topic (about 25):** sharper triggering per topic, but a constant context cost and descriptions that collide.
- **No guardrails, audits only:** quiet, but bugs are caught only when someone remembers to ask for an audit.
