# Fluenough decks

The decks and dictionaries of [Fluenough](https://github.com/aaronified/fluenough),
a free app that drills basic language skills with spaced repetition. The app
downloads them from here, so a change to a deck needs no app release.

They are licensed under CC BY-SA 4.0 ([LICENSE](LICENSE); what is not, in
[LICENCES.md](LICENCES.md)).

## What is here

| Path | What it is |
|---|---|
| `decks/<lang>/` | A language's decks: cores, their layers (`decks/<lang>/<native>/`) and its path, `<lang>-path.yaml` |
| `decks/fonts/` | Fonts the app downloads with a course, each with its licence text |
| `decks/themes.yaml`, `decks/sections.yaml`, `decks/creators/`, `decks/recommendations/` and the other top files | Data shared by the courses |
| `decks/index.json` | What the app downloads. A workflow writes it |
| `decks/review-queue.json` | The questions for reviewers. A workflow writes it from `docs/review-queue/` |
| `dictionaries/` | Dictionary packs and their index |
| `docs/review-queue/` | What deck builders were unsure of, for reviewers to check |
| `review-answers/` | Reviewers' answers to the daily questions |

The app, the validator, the index tools and the review bot are in the
[code repository](https://github.com/aaronified/fluenough). None of them is
kept here.

## Older versions of the app

Releases made before the decks moved here download from the code repository
instead, those since 0.9.0 from its `decks-live` branch. That branch is kept
as a copy of this repository for three months after the release that moves the
app here, and is then frozen. Update the app to keep getting new and improved
courses.

## Contributing

- Issues are tracked in
  [aaronified/fluenough](https://github.com/aaronified/fluenough/issues).
- How to write a deck: the wiki's
  [Deck building guide](https://github.com/aaronified/fluenough/wiki/Deck-Building-Guide)
  and [Deck format](https://github.com/aaronified/fluenough/wiki/Deck-Format).
- Read [AGENTS.md](AGENTS.md) before your first change.
- Open a pull request to `main`. Two checks must pass: "Validate decks" and
  "Released app reads the decks".

## Running the tools

Clone the code repository beside this one and lay its tools over this
checkout:

```sh
git clone https://github.com/aaronified/fluenough.git
git clone https://github.com/aaronified/fluenough-decks.git
python3 fluenough/tools/lay_tools.py fluenough-decks
cd fluenough-decks
python3 tools/validate_decks.py --next-id <lang>   # the next free card id
```

This copies `tools/`, `assets/`, `test/` and `lib/` into the decks checkout,
where git ignores them. Take card ids only after laying the tools: a code
checkout holds an old copy of the decks and would hand out ids already used.
