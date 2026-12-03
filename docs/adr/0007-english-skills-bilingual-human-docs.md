# Write skills in English and human docs in English and Spanish

`SKILL.md` files and their reference files are in English only: the agent reads them, and two language versions of one skill would trigger against each other and drift apart. Everything written for people (the README, docs pages, CONTRIBUTING) exists in both English and Spanish, and CI fails when a page exists in only one language. The i18n skills still test Spanish and other locales, whatever language the skills are written in.

## Considered Options

- **Everything bilingual, skills included:** doubles every skill and makes them collide.
- **English only:** simpler, but leaves out the Spanish-speaking readers the owner writes for.
