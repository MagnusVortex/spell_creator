# Roadmap

## Current phase: research setup

The repository now has project goals, this roadmap, and a research folder with empty templates. No source catalog has been filled in, and no spell corpus or balance findings exist yet.

## Next steps

Work in this order. Do not skip ahead to code.

### 1. Research

- Compile the official WotC publication list in [`research/source-catalog.md`](research/source-catalog.md) and mark each as included or excluded.
- Decide how to treat edge cases (for example reprints, revised 2024 versions, and playtest material) and record those decisions.
- Build the spell corpus notes in [`research/spell-corpus.md`](research/spell-corpus.md): which spells exist, where they appear, and which printing is the reference for 5.5e work.
- Keep [`research/open-questions.md`](research/open-questions.md) current as gaps appear.

### 2. Analysis

- Study official spells along the dimensions listed in [`research/balance-dimensions.md`](research/balance-dimensions.md).
- Write down patterns, outliers, and limits of the official set.
- Propose what a custom spell check should measure. Do not treat a proposal as settled until it is written up from the analysis.

### 3. Prototyping

- After research and analysis, prototype one or more balance methods.
- Only then consider user-facing tooling for drafting custom spells.

## Out of scope for now

- Application code, algorithms, scoring formulas, or a spell-building UI
- Invented spell statistics or balance numbers
- Homebrew, custom, or third-party spells as source material
- Copying or scraping copyrighted spell text into this repository
- Support for rulesets other than D&D 5.5e
- Final rulings on which sourcebooks to exclude (the catalog has a place for those decisions; they have not been made)

## Done when this setup pass is complete

- A new contributor can read the README and see the purpose, 5.5e focus, official-sources constraint, and where research lives
- Research has a small, navigable home with templates for the source catalog, spell corpus, balance dimensions, and open questions
