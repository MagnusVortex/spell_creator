# Spell corpus notes

Working notes for the official spell set. This file is a template ready for research to fill.

## Purpose

During research, record which official spells exist, where they are published, and both 2014 and 2024 printings when both exist. Analysis will use this corpus later. Do not invent entries.

## Rules for entries

- Official Wizards of the Coast publications only.
- Pull both 2014 and 2024 printings of a spell. Tag older versions as legacy so analysis can compare them. Follow the decision recorded in [`open-questions.md`](open-questions.md).
- Identify a spell by name. Same name means the same spell, even if the text changed. Later same-name text is current; older text is legacy. A different name is usually a different spell, except official renames, which stay one spell. Record both names.
- Store bibliographic metadata and short original notes. Do not paste copyrighted spell text.
- Leave mechanical fields blank until they are taken from the cited source.

## Corpus status

- Catalog of publications: filled in [`source-catalog.md`](source-catalog.md); spell list not started
- Spell list: not started
- Printing rule: pull both 2014 and 2024 printings; tag older versions as legacy (Magnus Vortex, 2026-12-24)
- Identity rule: same name is the same spell; official renames stay one spell and both names are recorded (Magnus Vortex, 2026-12-24)

## Spell index

| Spell name | Also known as | Level | School | Source publication | Printing | Legacy | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |

The index is empty. Add rows only from official sources.

## Per-spell note template

Copy this block into a separate file under `docs/research/` when a spell needs more than a table row. Name the file after the spell in kebab-case.

```markdown
# Spell name

- Source:
- Also known as:
- Printing:
- Legacy: yes / no
- Level:
- School:
- Casting time:
- Range:
- Components:
- Duration:
- Concentration: yes / no / unknown
- Ritual: yes / no / unknown

## Role notes

(Short original notes only. No pasted rules text.)

## Open questions

-
```

## Corpus questions

Track unresolved corpus issues in [`open-questions.md`](open-questions.md).
