# Working on the Fluenough decks

The wiki is the source of truth for documentation: https://github.com/aaronified/fluenough/wiki

Rules for everyone who changes this repository, people and their coding
agents. [CLAUDE.md](CLAUDE.md) adds what the owner asks of agents working for
them. Where the two differ, it wins for the owner's work.

## What this repository is

Data only: decks and dictionaries, and the workflows that check and index
them. [README.md](README.md) lists the folders. The app, the validator, the
index tools and the review bot are in
[aaronified/fluenough](https://github.com/aaronified/fluenough), and so are
the issues, the wiki and the releases. Point at an issue from here as
`aaronified/fluenough#123`. A change to a tool, the validator, the deck format
or the CI action is made there, never here.

## Lay the tools over this checkout first

The tools read the decks beside them, so they run from this checkout, with the
code repository's current copy laid over it. With the two checkouts side by
side, from the root of this one:

```sh
git -C ../fluenough pull                     # or clone it there first
python3 ../fluenough/tools/lay_tools.py .
python3 tools/validate_decks.py --next-id <lang>
```

- `lay_tools.py` copies `tools/`, `assets/`, `test/` and `lib/` over this
  checkout. `.gitignore` lists them: never commit them, and never edit them
  here. Lay them again after pulling the code repository.
- **Run `--next-id` only after laying the tools**, on a branch from an
  up-to-date `main`. In a code checkout it reads that repository's `decks/`,
  an old copy, and hands out ids already used. CI catches a clash with a card
  that exists, not the reuse of a deleted card's id.
- Run every other tool from this checkout too. Python 3.11 or later and
  PyYAML; `tools/README.md` (laid over) says what else a tool needs.

## Rules

### 1. Card ids are permanent. Never renumber, reuse or tidy them.

Every card id keys the review history of everyone who has studied the card.
Change one and their progress is orphaned. Reuse one and old history attaches
to new content. Gaps and odd orders are not a mess to clean up. To retire a
card, delete it. A new card takes `--next-id`. Whatever else the Deck format
calls permanent is kept the same way: theme, rule and passage ids, and the
order of a grammar deck's slots, among others.

### 2. Quote YAML values.

`true`, `false` and whole numbers are the only unquoted values. A bare `no`,
`yes`, `on` or `off` is a boolean to YAML 1.1 tools: the hiragana `の`
romanises to `no`, and that was a real bug ("YAML values" in the wiki's
[Deck format](https://github.com/aaronified/fluenough/wiki/Deck-Format)).

### 3. Leave the generated files alone.

Workflows write `decks/index.json`, `decks/review-queue.json` and
`dictionaries/index.json` after a merge. Do not edit them by hand or commit
your own run of `tools/deck_index.py`. On a conflict in one, take `main`'s
side.

### 4. Keep the bytes.

The app checks a downloaded file against the SHA-256 in an index. Keep
`.gitattributes` as it is. Do not reformat or rewrite files you are not
changing: patch a deck, do not regenerate it.

### 5. Content.

- The meaning of a card never changes.
- Readings are *based on* ISO 15919. Never say they strictly follow it. A word
  in a non-Latin script in any prose carries its reading: లేదు (lēdu).
- Telugu readings write a word-final anusvara (ం) as `ṁ`, course-wide (owner,
  2026-10-19).
- Say in a card's notes when its base word changes its stem.
- A deck is `license: "CC-BY-SA-4.0"`, and data taken from outside names its
  source, item by item
  ([third-party-licences](third-party-licences/README.md)).
- A new theme comes only by pull request.

## Branches, commits, pull requests

- Changes to decks and dictionaries go through a pull request to `main`.
  Branch from `main`, named `<area>/<short-description>`, such as
  `deck/fr-food`. One concern each.
- Two checks must pass: "Validate decks" and "Released app reads the decks".
- **Tests and the validator run only in CI** for agents: none runs them
  locally. Push, read CI's result, and say what you verified.
- Commit subjects in the imperative, under about 70 characters; the body says
  why. Where an agent wrote a substantial part, add a `Co-Authored-By:`
  trailer.
- Never force-push or rewrite history: the review bot reads old commits by id.
  Never create or push tags.
- A contributor's agent does not merge its own pull request. Every
  contributor's change gets a person's review.

## Definition of done

- [ ] Both checks are green
- [ ] No card id renumbered, reused, or removed and replaced
- [ ] A facet you doubt has its row in `docs/review-queue/`
      ([how](docs/review-queue/README.md))
- [ ] One independent review found nothing blocking, or its findings are fixed
