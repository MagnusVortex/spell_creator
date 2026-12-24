# spell_creator

Tools and methods for building custom, balanced spells, starting with Dungeons & Dragons 5th edition under the 2024 rules (5.5e).

The long-term goal is an algorithm (or a few) plus later tooling so a player or DM can draft a custom spell and get a grounded sense of whether it sits in line with official material.

## Scope

- **Rules:** D&D 5e, specifically 5.5e (2024).
- **Spell sources:** official Wizards of the Coast publications only. Custom and homebrew spells are out of scope.
- **Working assumption:** spells from all official WotC publications are in scope for now. A few sourcebooks may be ruled out later. Record any exclusion in [`docs/research/source-catalog.md`](docs/research/source-catalog.md).

## Current phase

This repository is in **research setup**. There is no application code yet. Work proceeds in order:

1. Research
2. Analysis
3. Prototyping

Do not start algorithm or tooling code until research and analysis are done. See [`docs/roadmap.md`](docs/roadmap.md).

## Where things live

| Path | Purpose |
| --- | --- |
| [`docs/project-goals.md`](docs/project-goals.md) | Overarching goal, 5.5e scope, official-only sources, later tooling |
| [`docs/roadmap.md`](docs/roadmap.md) | Current phase, next steps, and what is out of scope for now |
| [`docs/research/`](docs/research/) | Research notes, templates, and filing rules |

Start with [`docs/research/README.md`](docs/research/README.md) before adding notes.

## Contributing notes

- File research under `docs/research/` using the templates there.
- Cite the official publication (title and, when known, page or section). Do not paste copyrighted spell text.
- Do not add invented spell statistics, balance formulas, or findings that have not been gathered yet.
- Keep homebrew and third-party material out of the corpus.
