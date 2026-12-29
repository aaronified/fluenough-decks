# Rules for the owner's agents

The wiki is the source of truth for documentation: https://github.com/aaronified/fluenough/wiki

Read [AGENTS.md](AGENTS.md) before making changes: it has the rules that
protect every learner's progress, such as permanent card ids.

## Where the owner's decisions are

The owner's decisions about decks, each quoted and dated, are in the code
repository's
[CLAUDE.md](https://github.com/aaronified/fluenough/blob/main/CLAUDE.md):
which model does what, how many agents run at once, the order of the
languages and what is in scope now. Read its "Agents and models", "Git, PRs
and CI" and "Content and decks" sections before a deck session. Where it says
`decks-live`, it means this repository's `main`. Where it differs from this
file, it wins.

## Before a deck session

1. Have both repositories: this one to write, and `aaronified/fluenough` for
   the tools and the wiki, where the queue pages are.
2. Lay the tools over this checkout, from its root:
   `python3 ../fluenough/tools/lay_tools.py .`
3. Only then take card ids: `python3 tools/validate_decks.py --next-id <lang>`.

## Rules at a glance

- Every change to a deck, a dictionary, a review answer or the review queue
  goes through a pull request to `main`, with one review. A second review runs
  only if the first found a breaking bug.
- **Merge our own pull requests once CI passes** (owner, 2026-12-26: "Always
  merge after CI pass, for our PRs. For others' PRs, always review them
  yourself"). A pull request from anyone else is reviewed by the orchestrating
  session itself, not by a subagent, and asked about before it is merged.
- **Tests and the validator run only in CI** (owner, 2026-10-17). While CI is
  red, rerun only what failed (owner, 2026-11-12).
- **Watch CI properly** (owner, 2026-11-23): a "completed" notification is not
  a result. Read the output.
- Commit and push often to a work branch (owner, 2026-10-15). Never push a
  branch after its pull request has merged, and never push scratch, review or
  worktree branches (owner, 2026-10-24).
- Never create or push tags (owner, 2026-10-12). Never force-push or rewrite
  history.
- **Never stop anything** unless the owner explicitly asks (owner,
  2026-10-23).
- `homelab-stacks` is not part of this work: never clone, modify or push to it
  (owner, 2026-10-12).
- Contributor sessions (`DhyanendraSinghSikarwar`) follow
  [their own rules](https://github.com/aaronified/fluenough/wiki/Owner-Decisions-History#contributor-dhyanendrasinghsikarwar-2026-10-13).
- Deck content gets no changelog line and waits for no release (owner,
  2026-10-19: "This has nothing to do with the release. It is content.").
