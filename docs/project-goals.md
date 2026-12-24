# Project goals

## Overarching goal

Build an algorithm (or a couple) and later tooling so a user can create custom, balanced spells easily.

"Balanced" here means a custom spell can be compared with official spells of similar role and power, using criteria that research and analysis will define. Those criteria are not chosen yet.

## Rules focus

The first ruleset is **Dungeons & Dragons 5th edition**, specifically **5.5e (2024 rules)**.

Later editions or other games are possible after this ruleset is understood. They are not in the current plan.

## Spell sources

Research uses **official Wizards of the Coast publications only**. Custom spells, homebrew, and third-party material are excluded.

**Working assumption:** include spells from all official WotC publications for now. A few sourcebooks may be ruled out later.

- Record the catalog of publications, and whether each is included, in [`research/source-catalog.md`](research/source-catalog.md).
- Record any later exclusion in the exclusions section of that same file, with the reason.

Until a publication is listed as excluded, treat it as in scope under this assumption.

## Later tooling

After research and analysis, the project may add:

- A structured corpus of official spells (metadata and derived notes, not copied rules text)
- One or more balance methods grounded in that analysis
- Tooling that helps a user draft a custom spell and check it against those methods

Those pieces wait until the earlier phases are done. This repository currently holds project documentation and a place for research to live.

## Sequence

1. **Research** — catalog sources, gather official spell material under the filing rules, and note open questions.
2. **Analysis** — study how official spells vary along the balance dimensions, and decide what "balanced" should mean for a custom spell.
3. **Prototyping** — try candidate algorithms or checks against the analyzed corpus.

See [`roadmap.md`](roadmap.md) for the current phase and what is out of scope.
