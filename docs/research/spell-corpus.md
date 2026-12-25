# Spell corpus notes

Working notes for the official spell set.

Research date: 2026-12-24. This file records how the corpus was built. The lists themselves are in [`spell-index.md`](spell-index.md) and [`spell-printings.md`](spell-printings.md). No copyrighted spell text is copied here.

## Purpose

During research, record which official spells exist, where they are published, and both 2014 and 2024 printings when both exist. Analysis will use this corpus later. Do not invent entries.

## Rules for entries

- Official sources only, following [`source-catalog.md`](source-catalog.md) and the decisions in [`open-questions.md`](open-questions.md). Minecraft Creatures, playtest, homebrew, and pre-5e books are out.
- World of Warcraft 5e/5.5e sources, Acquisitions Incorporated, and both Tal'Dorei books are included as research sources to re-evaluate later.
- Pull both 2014 and 2024 printings. Tag older versions as legacy.
- A spell is identified by name. Later same-name text is current. Official renames stay one spell; both names are recorded.
- Record whether each spell was reprinted, and which sources it appears in.
- Store bibliographic metadata and short original notes. Do not paste copyrighted spell text.
- If a fact cannot be confirmed, mark it uncertain.

## Corpus status

- Catalog of publications: filled in [`source-catalog.md`](source-catalog.md)
- Spell list: filled on 2026-12-24
- Unique spells: 665
- Printings and source appearances recorded: 2492
- Spells with more than one recorded source: 440
- Printing rule: pull both 2014 and 2024 printings; tag older versions as legacy (Magnus Vortex, 2026-12-24)
- Identity rule: same name is the same spell; official renames stay one spell and both names are recorded (Magnus Vortex, 2026-12-24)

## How the list was built

Primary listing source: D&D Beyond public spell filters by source, which expose name, level, school, and a Legacy badge. Those pages were used for bibliographic facts only.

Cross-checks:

- Player's Handbook (2014): 361 spells after collapsing SRD license names into the published book names
- Player's Handbook (2024): 391 spells, matching the official update article
- System Reference Document 5.1: 319 spell headers
- System Reference Document 5.2: 334 headers, including 16 license names
- Basic Rules (2014): 319 spells
- 2024 D&D Free Rules: 339 spells
- Xanathar's Guide to Everything: 95 spells
- Tasha's Cauldron of Everything: 21 spells
- Elemental Evil Player's Companion: 43 spells, also recorded as Princes of the Apocalypse Appendix B reprints

Explorer's Guide to Wildemount dunamancy spells were added from the official D&D Beyond dunamancy spotlight and a secondary bibliographic table, because the public D&D Beyond source filter returned only Shape Water for that book.

## Identity notes

Official 2024 renames recorded as one spell:

- Branding Smite → Shining Smite
- Feeblemind → Befuddlement

SRD license names are also-known-as values, not separate spells. Examples: Acid Arrow / Melf's Acid Arrow; Arcane Hand / Bigby's Hand; Hideous Laughter / Tasha's Hideous Laughter.

Summon Dragon (2024) and Summon Draconic Spirit (Fizban's) are kept as separate spells. A rename is not confirmed in the official 2024 terminology table retrieved for this project.

## Current versus legacy

- If a spell has a 5.5e printing, earlier 2014 printings are legacy.
- If a later 5.5e book reprints a spell, the earlier 5.5e printing is legacy. Example: Catnap in Xanathar's Guide to Everything is legacy; the Arcana Unleashed printing is current.
- Free Rules (2024) and SRD 5.2 reprints of current 5.5e text are recorded and are not tagged legacy.
- A 2014-only spell that was never reprinted in 5.5e stays current. Example: Absorb Elements.

## Research sources

Spells from these sources are tagged `included-research` in the printings table:

- Acquisitions Incorporated
- Dungeons & Dragons: World of Warcraft
- World of Warcraft: Icecrown Citadel
- Tal'Dorei Campaign Setting Reborn

Tal'Dorei Campaign Setting (2017) is in research. No unique new spell names were confirmed; the Blood Domain list uses existing spells.

## Included digital sources

D&D Beyond Drops are in scope. Decision: Magnus Vortex, 2026-12-24. The corpus records 15 unique Drops spells, plus a tag for Armor of Agathys. Those printings are tagged `included`.

Dungeon Masters: Living Spells Play-Along Pack is in scope. Decision: Magnus Vortex, 2026-12-24. The pack's Friends tag is recorded as an appearance of the existing Friends cantrip.

## Local description cache

Official spell details are cached locally for later work at `local/spell-description-cache/`. That directory is gitignored. Tracked docs do not contain spell text.

Structured records are in `local/spell-description-cache/records/`, one file per needed name-and-edition printing. On 2026-12-25, 1054 of 1054 needed printings were checked from official D&D Beyond spell pages in a signed-in session, with an 8-second pause between page loads. All 1054 records have every requested field. A field is stored as present or absent. Absent means the official page left that stat empty.

Fields held in each structured record:

- level
- casting time
- range/area
- components
- duration
- school
- attack/save
- damage/effect
- full description
- available for
- source

`damage/effect` was absent on 43 of the 1054 official pages. The other requested fields were present on every checked page. Available-for tags on those pages were class tags. No subclass, feat, species, or background tags appeared in the Available For block.

Earlier description-only markdown files remain in the same gitignored cache. 2014 and 2024 printings stay distinct.

## Gaps and uncertain facts

- D&D Beyond tagged Dungeon Master's Guide (2014) and Monster Manual (2014) with the 319 Basic Rules spells. Those tags were not treated as confirmed spell-description reprints.
- Monster Manual (2025), Volo's Guide to Monsters, Mordenkainen's Tome of Foes, Monsters of the Multiverse, Astarion's Book of Hungers, and Netheril's Fall may list spells on creature stat blocks. Public D&D Beyond filters returned no spell-description rows for those books.
- Call of the Netherdeep, Arcana Unleashed: Deadfall, Forgotten Realms: Adventures in Faerûn, D&D Encounters: Deadmines Dungeon, and the starter sets returned no unique spell-description rows on D&D Beyond.
- Other official 5e adventures omitted from the catalog, including Curse of Strahd and Vecna: Eve of Ruin, returned no spell-description rows on D&D Beyond. Creature lists in those books were not exhaustively transcribed.
- Tal'Dorei Campaign Setting (2017) is not on D&D Beyond. Domain-list appearances of existing spells were not fully transcribed.
- Princes of the Apocalypse returned no D&D Beyond spell rows. Appendix B is recorded as a reprint of the Elemental Evil spells.
- Some later books tag existing spells because a subclass, feat, or creature uses them. Those tags are kept as appearances. They do not by themselves make an earlier printing legacy.
- Level or school is marked in the index Notes column when printings disagree.

## Spell index

The identity index is in [`spell-index.md`](spell-index.md). One row per spell.

## Printings

The printing table is in [`spell-printings.md`](spell-printings.md). One row per spell per source.

| Spell name | Also known as | Level | School | Source publication | Printing | Legacy | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |

The template table above is superseded by the two index files.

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
