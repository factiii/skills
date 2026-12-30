# Factiii skills

Every skill here was written and reviewed on [factiii.com/s/skills](https://factiii.com/s/skills). This repo is a read-only copy of that page, in the `SKILL.md` format agents install from.

## Install

```bash
npx skills add factiii/skills                    # choose from the list
npx skills add factiii/skills --skill <name>     # one skill
```

In Claude Code:

```
/plugin marketplace add factiii/skills
```

## Where these come from

- **The source is [factiii.com/s/skills](https://factiii.com/s/skills).** A skill is a post there: its title is the one-line description, its body is the instructions.
- **A moderator reads every skill before it is listed.** Only approved skills are copied here. One that is rejected, deleted, or edited and waiting for review again is removed from this repo until it is approved.
- **This repo loads them, nobody pushes them.** A scheduled GitHub Action (`.github/workflows/sync.yml`) asks factiii.com for the approved skills every 15 minutes and commits whatever changed (`scripts/sync.mjs`). An approval shows up here within about 20 minutes.
- **Each skill keeps its folder.** `skills/<name>/SKILL.md` is named once and found again by the `uuid` in its frontmatter, so an install command keeps working after the author renames the skill.

## Add or change a skill

Submit it from the Skills tab in [Oakbox](https://oakbox.me) (inside Ask, on the web or the phone). It is posted to [factiii.com/s/skills](https://factiii.com/s/skills) and listed once a moderator approves it. Authors edit their own skills in the same place, and an edit goes back through review.

**Do not open a pull request against `skills/` or this README.** Both are rewritten from factiii.com on every sync, so a change made here is lost at the next one. Pull requests for the sync itself (`scripts/`, `.github/`) are welcome.

## Skills (1)

- [2026-tax-return-prep](skills/2026-tax-return-prep/SKILL.md): 2026 Tax Return Prep (by @jon)
