## What this changes

<!-- One or two sentences: which language, which units or decks. Point at an
     issue as aaronified/fluenough#123. -->

## What I verified

<!-- Say what you actually checked, and what you did not. -->

## Checklist

- [ ] "Validate decks" and "Released app reads the decks" are green
- [ ] I have the right to contribute this content, and `license` says so
- [ ] No existing card id was renumbered, reused or removed-and-replaced
- [ ] New card ids came from `--next-id`, run after laying the tools over this checkout
- [ ] Romanisations and other bare values are quoted (`"no"`, not `no`)
- [ ] A card whose base changes its stem has a note saying so (రావడం (rāvaḍam) → వచ్చ- (vacc-))
- [ ] `language.tts` is set if the language has regional variation
- [ ] Every `language` and `native` block has its ISO 639-3 code (`iso639_3`)
- [ ] A new language comes with a `<code>-facts.yaml` of 30+ facts, or an issue for one
- [ ] No generated index or review queue file, and no laid-over tool, is in the diff
- [ ] One concern only; rebased on `main`
- [ ] Agent assistance disclosed with a `Co-Authored-By:` trailer, if any

New here? See [AGENTS.md](https://github.com/aaronified/fluenough-decks/blob/main/AGENTS.md)
and [Contributing](https://github.com/aaronified/fluenough/wiki/Contributing).

By opening this pull request you agree to license your contribution under
CC BY-SA 4.0. No CLA is required.
