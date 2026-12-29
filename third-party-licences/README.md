# Third-party licences

What in this repository is not Fluenough's own, the licence each part carries,
and where its text is. The decks themselves are under CC BY-SA 4.0
([LICENSE](../LICENSE); [why](https://github.com/aaronified/fluenough/wiki/ADR-0040-Decks-Are-Cc-By-Sa)),
except what is listed here.

| What | Where it is | Licence | Text and notices |
|---|---|---|---|
| Fonts | `decks/fonts/<script>/` | SIL Open Font License 1.1 | [fonts/](fonts/README.md): one copy per font; each also stays beside its font |
| Dictionary packs | `dictionaries/<lang>/` | CC BY-SA 4.0, with the Tatoeba sentences in a pack still under CC BY 2.0 FR | [dictionaries.md](dictionaries.md): each pack's `LICENSE.txt` and `NOTICE.md` |
| Tatoeba sentences and translations | `decks/`, `dictionaries/` | CC BY 2.0 FR | [text-sources.md](text-sources.md#tatoeba) |
| Wiktionary, Wikipedia and other sources | `decks/`, `dictionaries/` | as each item's `source` names | [text-sources.md](text-sources.md) |
| Quoted works and sayings | `decks/` | public domain, oral tradition, CC BY-SA 4.0 or CC0 1.0, as each `source` block states | [quoted-works.md](quoted-works.md) |
| Pictures and recordings | `decks/` | public domain, CC0 1.0, CC BY 3.0, CC BY-SA 3.0 | [pictures-and-recordings.md](pictures-and-recordings.md) |
| The phone in the screenshots | `screenshots/` | CC BY 4.0 | [pictures-and-recordings.md](pictures-and-recordings.md#screenshots) |
| Workflow files | `.github/workflows/` | GPL-3.0, as the code repository's code | [texts/GPL-3.0.txt](texts/GPL-3.0.txt) |

## Licence texts

| Licence | Copy here | Official address |
|---|---|---|
| CC BY 4.0 | [texts/CC-BY-4.0.txt](texts/CC-BY-4.0.txt) | <https://creativecommons.org/licenses/by/4.0/legalcode> |
| CC BY-SA 4.0 | [texts/CC-BY-SA-4.0.txt](texts/CC-BY-SA-4.0.txt) | <https://creativecommons.org/licenses/by-sa/4.0/legalcode> |
| CC BY-SA 3.0 | [texts/CC-BY-SA-3.0.txt](texts/CC-BY-SA-3.0.txt) | <https://creativecommons.org/licenses/by-sa/3.0/legalcode> |
| CC BY 3.0 | [texts/CC-BY-3.0.txt](texts/CC-BY-3.0.txt) | <https://creativecommons.org/licenses/by/3.0/legalcode> |
| CC BY 2.0 FR | [texts/CC-BY-2.0-FR.txt](texts/CC-BY-2.0-FR.txt) | <https://creativecommons.org/licenses/by/2.0/fr/legalcode> |
| CC0 1.0 | [texts/CC0-1.0.txt](texts/CC0-1.0.txt) | <https://creativecommons.org/publicdomain/zero/1.0/legalcode> |
| SIL OFL 1.1 | [beside each font](fonts/README.md) | <https://openfontlicense.org> |
| GPL-3.0 | [texts/GPL-3.0.txt](texts/GPL-3.0.txt) | <https://www.gnu.org/licenses/gpl-3.0.html> |

The CC BY 4.0, CC BY 3.0, CC BY-SA 3.0 and CC0 1.0 texts are from the
`spdx-license-list` package (6.12.0) on npm. The CC BY-SA 4.0 text is a copy of
[LICENSE](../LICENSE), and the GPL-3.0 text of the code repository's `LICENSE`.

The licence files beside the fonts and dictionary packs stay where they are,
because apps download them from there. This folder holds copies and indexes.

History from before the decks had a repository of their own (it began as the
`decks-live` branch of
[aaronified/fluenough](https://github.com/aaronified/fluenough)) keeps the
licences it was made under.
