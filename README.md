# Fluenough decks

The decks and dictionaries of
[Fluenough](https://github.com/aaronified/fluenough), a free app that drills
basic language skills with spaced repetition. The app downloads them from here,
so a change to a deck reaches learners without an app release.

The app, its releases, its issues and its wiki are in the code repository,
**[aaronified/fluenough](https://github.com/aaronified/fluenough)**
([download the app](https://github.com/aaronified/fluenough/releases/latest),
[app wiki](https://github.com/aaronified/fluenough/wiki),
[languages and levels](https://github.com/aaronified/fluenough#courses)).

The decks are licensed under CC BY-SA 4.0 ([LICENSE](LICENSE)). What is not
ours is listed [at the end](#third-party-licences-and-acknowledgements).

<p align="center">
  <img src="screenshots/learning-session.gif" width="320" alt="A lesson in the app: new Bengali words are shown and one is asked what it means, then new sentences are shown and put in order; one is asked again by ear, and Learned appears">
</p>

## What is here

| Path | What it is |
|---|---|
| `decks/<lang>/` | A language's decks: cores, their layers (`decks/<lang>/<native>/`) and its path, `<lang>-path.yaml` |
| `decks/fonts/` | Fonts the app downloads with a course, each with its licence text |
| `decks/themes.yaml`, `decks/sections.yaml`, `decks/creators/`, `decks/recommendations/` and the other top files | Data shared by the courses |
| `decks/index.json` | What the app downloads. A workflow writes it |
| `decks/review-queue.json` | The questions for reviewers. A workflow writes it from `docs/review-queue/` |
| `dictionaries/` | Dictionary packs, each with its licence and notice, and their index |
| `docs/review-queue/` | What deck builders were unsure of, for reviewers to check |
| `review-answers/` | Reviewers' answers to the daily questions |
| `third-party-licences/` | Licences and credits of everything here that is not ours |
| `screenshots/` | The pictures in this page |

The app, the validator, the index tools and the review bot are in the code
repository. None of them is kept here.

## How a deck is made

A course is one language taught from another, such as Bengali from English. A
deck is usually two files: the **core** holds the language learnt (the word,
its reading, IPA, base words, examples) and a **layer** holds one explaining
language's meanings and notes, under `decks/<lang>/en/`, `hi/` or `bn/`. One
core can so be taught from several languages. The language's **path** lists its
decks in teaching order, in units towards A1, A2 and B1. Besides words and
grammar, decks teach scripts and sounds and hold reading passages, culture and
situations.

Many decks were written without a native speaker. They are tagged
`unreviewed`, and the app says so until [reviewers](#how-reviewing-works) have
checked them.

Card ids are permanent: they key every learner's review history.

**Where the words come from.** Decks name the outside sources they use:
Wiktionary for the words of many of the newer courses, and Tatoeba for many
example sentences. Much else is written for the decks, the reading passages
among it, apart from a few passages quoted from books. Many cards, sourced or
written, have not been checked by a native speaker. Where sources run out, a
course stops early
([level reached](https://github.com/aaronified/fluenough#courses)). Invented
languages whose vocabulary is commercially owned, such as Klingon, Quenya and
High Valyrian, are not included.

The full instructions are on the wiki:
[Deck building guide](https://github.com/aaronified/fluenough/wiki/Deck-Building-Guide)
and [Deck format](https://github.com/aaronified/fluenough/wiki/Deck-Format).

## Contributing a deck

You need the right to publish what you add under CC BY-SA 4.0. No contributor
agreement is required.

1. Pick or open an issue in
   [aaronified/fluenough](https://github.com/aaronified/fluenough/issues), where
   deck issues are tracked.
2. Read [AGENTS.md](AGENTS.md), which has the rules for people and their coding
   agents.
3. Clone the code repository beside this one and lay its tools over this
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
4. Write the core and the English layer. Name the source of anything taken from
   outside, and add a row to [`docs/review-queue/`](docs/review-queue/README.md)
   for each detail you are unsure of.
5. Open a pull request to `main`. Two checks must pass: "Validate decks" (the
   deck validator) and "Released app reads the decks" (the latest release can
   still read them). A contributor's change is reviewed by a person.
6. After the merge, workflows write the indexes, and apps get the change with
   their next deck update.

## How reviewing works

A speaker who knows both languages of a course can review it from the app, with
no GitHub account and no programming. The rules: you read both languages and
both scripts; the meaning of a card never changes; you review the content and
the order, and may suggest where a card belongs; a new theme comes by pull
request.

<p align="center">
  <img src="screenshots/review.gif" width="300" alt="Reviewing the Family unit of Bengali in the app: cards marked right or given a suggestion, others still to check, and the Send review button">
</p>

### From the app to a merged change

1. **Turn it on** in Settings > Review decks, and tick the courses you review.
   Where a course has a test, a short one comes first. The app then makes your
   reviewer code, like `FL-XXXX-XXXX-C`.
2. **Check.** Mark a card **Looks right**, or **Suggest a change** and say why.
   Accept, edit or reject what other reviewers proposed. The app also asks a few
   daily questions, the deck builders' doubts first.
3. **Send review** opens your mail app with a message to the project, one file
   per deck. Nothing is sent until you send that mail.
4. **The mail becomes an issue and a pull request.** A workflow in the code
   repository reads the mail every 15 minutes, files an issue naming only the
   code and the languages, and its review bot opens a pull request here. A
   suggestion is written on its card as `proposed`, which learners never see.
   A **Looks right** adds your code to the card. The bot merges these pull
   requests once the two checks pass. Suggestions the bot cannot write, such as
   list items, facts and flags, are left for the owner.
5. **Agreement changes the card.** When another reviewer accepts a proposal as
   it is written, the bot opens a second pull request that writes it into the
   card, and merges it once the checks pass. The proposer and one other make
   the two reviews a change needs. A proposal whose text has changed since is
   dropped.
6. **A "No" to a daily question** opens a pull request that stays open until a
   second reviewer answers: the same answer merges it, a "Yes" closes it.
7. **Learners get the change** with their next deck update. A deck file where
   every detail of every card has two reviews is tagged `reviewed` in place of
   `unreviewed`.

The owner can undo any change. Your reviewer code, your languages and your
suggestions are public; your mail address and your test result are not. Signed
reviewer keys, with which the owner can mark a reviewer as Verified, are built,
but no signing key has been set up yet.

More: the
[Reviewing guide](https://github.com/aaronified/fluenough/wiki/Reviewing-Guide)
for reviewers, and the
[review bot's setup](https://github.com/aaronified/fluenough/wiki/Review-Bot-Setup)
and [decision record](https://github.com/aaronified/fluenough/wiki/ADR-0038-Review-Proposals)
for how it works.

## The review queue

[`docs/review-queue/`](docs/review-queue/README.md) has one table per language
of what deck builders could not settle: a card id, a question, who raised it
and when. A workflow turns the tables into `decks/review-queue.json`, and the
app asks those cards first in the daily questions. A person removes a row once
it is answered; no bot edits these files.

## Older versions of the app

Releases from 0.21.0 download from this repository. Releases 0.9.0 to 0.20.0
download from the code repository's `decks-live` branch, which is a copy of
this repository until **2027-03-31**. After that day the copy is frozen, and
kept: older apps still download it, but get no new or improved courses.
Releases before 0.9.0 get no deck updates. Update the app to keep getting them.

## Third-party licences and acknowledgements

<details>
<summary>What is here that is not ours, with thanks</summary>

The full index, with the licence texts, is in
[third-party-licences/](third-party-licences/README.md).

- **Fonts.** The Noto fonts by The Noto Project Authors and Adobe, and sitelen
  seli kiwen by Rebecca Bettencourt, under the SIL Open Font License 1.1
  ([fonts](third-party-licences/fonts/README.md)).
- **Dictionary packs.** Built from Wiktionary (CC BY-SA 4.0), Tatoeba (CC BY
  2.0 FR) and Wikidata (CC0 1.0), the English pack's words chosen by their
  counts in FrequencyWords (Hermit Dave, CC BY-SA 4.0, from OpenSubtitles) and
  the Google Books Ngram datasets (CC BY 3.0), and published under CC BY-SA 4.0
  ([packs and notices](third-party-licences/dictionaries.md)).
- **Tatoeba** contributors, for example sentences and translations, under
  [CC BY 2.0 FR](third-party-licences/text-sources.md#tatoeba).
- **Wiktionary, Wikipedia, Wikisource, Wikiquote, Wikivoyage, Wikibooks,
  Wikidata and the Wikimedia Incubator** test wikis, and the other sources the
  decks name ([text and data sources](third-party-licences/text-sources.md)).
- **Writers quoted** from public-domain and freely licensed works, and the
  sayings of oral tradition ([quoted works](third-party-licences/quoted-works.md)).
- **Pictures and recordings** from Wikimedia Commons, among them recordings by
  Peter Isotalo and pictures by Onef9day, Kondicherry and AnonMoos
  ([each one's licence](third-party-licences/pictures-and-recordings.md)).
- **The phone around the screenshots** is the Samsung Galaxy S25 Ultra 3D model
  by [mistJS](https://sketchfab.com/mistjs), under
  [CC BY 4.0](third-party-licences/texts/CC-BY-4.0.txt), rendered with
  [appscreen](https://github.com/yuzu-hub/appscreen)
  ([details](third-party-licences/pictures-and-recordings.md#screenshots)).
- **Workflow files** (`.github/workflows/`) are under
  [GPL-3.0](third-party-licences/texts/GPL-3.0.txt), as the code is.

</details>
